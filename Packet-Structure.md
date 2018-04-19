```c
{
  int32_t prefix
  int32_t version // reasonable assumption
  int32_t command // probably, though likely multiple fields here
  int32_t payloadSize // a 32bit payload is potentially huge, so there could be other fields here
  char[] payload
  int32_t crc // everything through the payload, be sure to include the prefix
  int32_t suffix // essentially the marker to know that we can consider parsing another message
}
```