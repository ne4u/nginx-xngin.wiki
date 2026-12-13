# Fuzzing

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [agents/go/xngin/fuzz_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go)
- [agents/go/xngin/proto.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go)
- [agents/go/xngin/proto_test.go](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto_test.go)
- [agents/rust/src/proto.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto.rs)
- [agents/rust/src/proto_tests.rs](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs)

</details>



The purpose of this page is to detail the protocol robustness and fuzz testing strategy implemented for the XNAP binary protocol across the Go and Rust SDKs. Fuzzing and rigorous test suites ensure that protocol decoders handle malformed, truncated, or malicious streams safely without panicking, crashing, or entering infinite loops.

---

## 1. Go Protocol Fuzzing and Malformed Input Tests

The Go implementation includes native fuzz tests and deterministic regression suites located in `agents/go/xngin/fuzz_test.go` [agents/go/xngin/fuzz_test.go:1-167](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L1-L167). These targets leverage Go's built-in fuzzing engine (`go test -fuzz`) to test frame parsing, key-value extraction, malformed length rejection, and re-marshaling invariants.

### Implementation Details

The entry point for Go fuzzing is `FuzzFrames` [agents/go/xngin/fuzz_test.go:82-100](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L82-L100). It seeds the fuzzer with baseline frame headers, empty byte slices, and known malformed length variants defined in `malformedLengths` [agents/go/xngin/fuzz_test.go:30-42](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L30-L42). 

The data flow during fuzz execution proceeds as follows:
1. `ParseFrames(data)` is invoked on the raw input bytes [agents/go/xngin/fuzz_test.go:89](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L89). If an error occurs due to invalid frame structure, the fuzzer returns early [agents/go/xngin/fuzz_test.go:90-92](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L90-L92).
2. For each successfully parsed frame (`fr`), `ParseKV(fr.Payload)` and `parseNotify(fr.Payload)` are executed to validate payload decoding resilience [agents/go/xngin/fuzz_test.go:93-95](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L93-L95).
3. Finally, `fr.Marshal()` validates that decoded frames can be re-serialized without panic [agents/go/xngin/fuzz_test.go:97](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L97).

In addition to generative fuzzing, `TestMalformedLengthsRejected` verifies that attacker-controlled huge lengths in frames, strings, names, and string lists correctly return `ErrProtocol` [agents/go/xngin/fuzz_test.go:57-65](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L57-L65) rather than causing integer overflows or buffer overruns. Connection-level resilience is tested via `TestServeConnSurvivesMalformedInput`, which verifies that bad payloads do not tear down the connection loop for valid subsequent streams [agents/go/xngin/fuzz_test.go:141-167](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L141-L167).

```mermaid
graph TD
    Data["RawInputData"] --> FuzzFrames["FuzzFrames() agents/go/xngin/fuzz_test.go:82"]
    FuzzFrames --> ParseFrames["ParseFrames() agents/go/xngin/fuzz_test.go:89"]
    ParseFrames --> CheckErr{"Err != nil?"}
    CheckErr -->|Yes| Return["Return Early agents/go/xngin/fuzz_test.go:90"]
    CheckErr -->|No| Loop["For Each Frame agents/go/xngin/fuzz_test.go:93"]
    Loop --> ParseKV["ParseKV() agents/go/xngin/fuzz_test.go:94"]
    Loop --> ParseNotify["parseNotify() agents/go/xngin/fuzz_test.go:95"]
    Loop --> Marshal["fr.Marshal() agents/go/xngin/fuzz_test.go:97"]
```
*Figure 1: Go Codec Fuzzing Data Flow*

Sources: [agents/go/xngin/fuzz_test.go:1-167](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/fuzz_test.go#L1-L167)

---

## 2. Rust Protocol Robustness and Codec Tests

For the Rust SDK, protocol parsing resilience is validated via extensive unit tests in `agents/rust/src/proto_tests.rs` [agents/rust/src/proto_tests.rs:1-215](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L1-L215). These tests cover edge cases such as varint and svarint roundtrips [agents/rust/src/proto_tests.rs:3-22](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L3-L22), value serialization invariants [agents/rust/src/proto_tests.rs:25-48](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L25-L48), partial frame buffering [agents/rust/src/proto_tests.rs:70-78](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L70-L78), and bounds checks.

### Key Robustness Checks

- **Oversized Frame Rejection**: `feed_rejects_oversized_frame` ensures that frame headers declaring sizes exceeding `DEFAULT_MAX_FRAME` trigger an immediate protocol error rather than allocating excessive memory [agents/rust/src/proto_tests.rs:175-190](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L175-L190).
- **Huge Count Protection**: `strlist_huge_count_is_err_not_abort` validates that STRLIST structures with massive element counts (e.g., $2^{60}$) are safely rejected with an error instead of causing resource exhaustion [agents/rust/src/proto_tests.rs:112-117](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L112-L117).
- **Lossy UTF-8 Decoding**: Tests such as `str_invalid_utf8_decodes_lossily` ensure that invalid UTF-8 sequences in agent strings, headers, or lists are handled via lossy replacement (`\u{FFFD}`) rather than panicking [agents/rust/src/proto_tests.rs:138-172](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L138-L172).

```mermaid
graph TD
    WireInput["WireBuffer"] --> Reader["Reader::new(&b) agents/rust/src/proto_tests.rs:8"]
    Reader --> VarintDecode["r.varint() agents/rust/src/proto_tests.rs:9"]
    VarintDecode --> CheckEOF["r.eof() agents/rust/src/proto_tests.rs:10"]
    WireInput --> Feed["feed(&mut buf) agents/rust/src/proto_tests.rs:59"]
    Feed --> FeedMax["feed_max(&mut buf, limit) agents/rust/src/proto_tests.rs:187"]
    FeedMax --> MaxFrameCheck["DEFAULT_MAX_FRAME Validation agents/rust/src/proto_tests.rs:175"]
```
*Figure 2: Rust Protocol Decoding and Bounds Checking*

Sources: [agents/rust/src/proto_tests.rs:1-215](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto_tests.rs#L1-L215), [agents/rust/src/proto.rs:1-212](https://github.com/ne4u/nginx-xngin/blob/main/agents/rust/src/proto.rs#L1-L212)

---

## 3. Protocol Error Handling and Decoding Primitives

Both Go and Rust decoders implement strict validation layers to prevent malformed frames from causing undefined behavior. 

In Go, the internal `decoder` struct uses explicit checks (`need` and `take`) to ensure that slice boundaries are never violated [agents/go/xngin/proto.go:231-276](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L231-L276). Length fields are decoded as `uint64` values and compared against `d.remaining()` before slicing buffers:

```go
func (d *decoder) take(n uint64) ([]byte, error) {
	if n > d.remaining() {
		return nil, ErrProtocol
	}
	b := d.buf[d.pos : d.pos+int(n)]
	d.pos += int(n)
	return b, nil
}
```
*(See [agents/go/xngin/proto.go:231-276](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L231-L276))*

When malformed varints or framing parameters are encountered, both SDKs return `ErrProtocol` [agents/go/xngin/proto.go:82](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L82), allowing agent connection handlers to isolate and drop misbehaving streams without crashing the server process.

Sources: [agents/go/xngin/proto.go:1-290](https://github.com/ne4u/nginx-xngin/blob/main/agents/go/xngin/proto.go#L1-L290)

