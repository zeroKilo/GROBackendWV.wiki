This is a simple remote method call protocol that lies on top of the [PRUDP Protocol](https://github.com/zeroKilo/GRPBackendWV/wiki/PRUDP-Protocol).

### **Request Format**
| Offset | Size | Description |
| -------- | -------- | -------- |
| 0x0 | 4 | Size, excluding this field |
| 0x4 | 1 | [Protocol id](https://github.com/zeroKilo/GRPBackendWV/wiki/Protocols), ORed with 0x80 |
| 0x5 | 4 | Call id, an incrementing number used to match a response to the right request |
| 0x9 | 4 | Method id |
| 0xD | ... | Method parameters |

# **Response Format**
| Offset | Size | Description |
| -------- | -------- | -------- |
| 0x0 | 4 | Size, excluding this field |
| 0x4 | 1 | [Protocol id](https://github.com/zeroKilo/GRPBackendWV/wiki/Protocols) |
| 0x5 | 1 | 0=Error 1=Success |

**On success:**

| Offset | Size | Description |
| -------- | -------- | -------- |
| 0x6 | 4 | Call id |
| 0xA | 4 | Method id, ORed with 0x8000 |
| 0xE | ... | Response data |