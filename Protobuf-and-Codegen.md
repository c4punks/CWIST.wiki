# Protobuf and Codegen

*Header:* `<cwist/net/grpc/protobuf.h>`; generator: `cwist proto`

CWIST includes a small Protobuf wire-format runtime and a code generator that
turns proto3 definitions into C structs with encode, decode and free
functions. No `protoc` plugin or libprotobuf is needed.

## Generating code

```sh
cwist proto api.proto --output api.cwist.pb.h
# or from a descriptor set produced by protoc:
protoc --descriptor_set_out=api.pb api.proto
cwist proto api.pb --output api.cwist.pb.h        # auto-detected; --descriptor-set forces it
```

For

```proto
syntax = "proto3";
package demo;

message Inner { string note = 1; sint64 delta = 2; }
message Outer {
  string name = 1;
  int64 id = 2;
  repeated Inner items = 7;
}
service Greeter { rpc SayHello (Outer) returns (Inner); }
```

the generated header (one file, `static inline` functions) contains:

| Generated | Example |
|---|---|
| a struct per message | `struct demo_Outer { ...; demo_Inner *items; size_t items_count; }` |
| encoder | `int demo_Outer_encode(cwist_pb_writer *w, const demo_Outer *m)` |
| decoder | `int demo_Outer_decode(cwist_pb_reader *r, demo_Outer *m)` |
| destructor for decoded data | `void demo_Outer_free(demo_Outer *m)` |
| enums | `typedef enum demo_Color { demo_Color_COLOR_RED = 1, ... }` |
| `oneof` | a `_case` enum and a union member |
| `map<K,V>` | an `...Entry` struct array |
| gRPC method paths | `#define demo_Greeter_SayHello_PATH "/demo.Greeter/SayHello"` |

Supported field types: scalars (`int32/64`, `uint32/64`, `sint32/64`, `bool`,
`string`, `bytes`), `fixed32/64`, `sfixed32/64`, `float`, `double`, enums,
nested message fields, `repeated` (packed numerics), `oneof` and `map`. With
descriptor-set input, nested type declarations are flattened.

```c
#include "api.cwist.pb.h"

demo_Outer out = {.name = "x", .id = 7};
cwist_pb_writer w;
cwist_pb_writer_init(&w);
demo_Outer_encode(&w, &out);
/* w.data, w.len: the serialized message */

cwist_pb_reader r;
cwist_pb_reader_init(&r, w.data, w.len);
demo_Outer back = {0};
if (demo_Outer_decode(&r, &back) == 0) { /* ... */ }
demo_Outer_free(&back);
cwist_pb_writer_free(&w);
```

## Runtime API

### Writer

| Function | Description |
|---|---|
| `void cwist_pb_writer_init(cwist_pb_writer *w)` / `void cwist_pb_writer_free(cwist_pb_writer *w)` | Growable output buffer (`data`, `len`, `cap`). |
| `int cwist_pb_write_varint(w, uint64_t v)` / `cwist_pb_write_key(w, field, wire_type)` | Raw varint and field key. |
| `cwist_pb_write_uint64_field`, `_int64_field`, `_bool_field` | Varint fields. |
| `cwist_pb_write_fixed32_field`, `_fixed64_field`, `_float_field`, `_double_field` | Fixed-width fields. |
| `cwist_pb_write_bytes_field(w, field, data, len)`, `cwist_pb_write_string_field(w, field, str)` | Length-delimited fields. |
| `cwist_pb_write_raw32`, `cwist_pb_write_raw64`, `cwist_pb_writer_reserve` | Low-level helpers. |

All return `0` on success and `-1` on allocation failure.

### Reader

| Function | Description |
|---|---|
| `void cwist_pb_reader_init(cwist_pb_reader *r, const void *data, size_t len)` | Start reading a buffer. |
| `int cwist_pb_read_field(cwist_pb_reader *r, cwist_pb_field *f)` | Read the next field: `number`, `wire_type`, and either `varint` or `bytes`/`len` (fixed-width values are in `bytes`; decode with `cwist_pb_load32_le`, `cwist_pb_load64_le`, `cwist_pb_load_float`, `cwist_pb_load_double`). |
| `int cwist_pb_skip_field(cwist_pb_reader *r, const cwist_pb_field *f)` | Skip an unknown field. |
| `int cwist_pb_read_varint(cwist_pb_reader *r, uint64_t *out)` | Raw varint. |
| `uint64_t cwist_pb_zigzag_encode(int64_t)` / `int64_t cwist_pb_zigzag_decode(uint64_t)` | `sint32`/`sint64` mapping. |

Wire types: `CWIST_PB_VARINT`, `CWIST_PB_64BIT`, `CWIST_PB_LEN`,
`CWIST_PB_32BIT`.

Use the generated code or the runtime with the [gRPC Server](gRPC-Server) and
[gRPC Client](gRPC-Client). Tests: `tests/test_proto_gen.c`,
`tests/test_proto_desc.c`.
