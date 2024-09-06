The RFCs used to build the application are documented in the source. Currently, only multipart/form-data is supported, but implementation for related, alternate and other multipart subtypes has already started - mainly for Email Viewer.

The base of the application is a stream implementation that supports binary operation on ServiceNow attachments and Scripted REST API.\
Some ServiceNow scripts do such processing already, e.g. for certificate or Virtual Agent related operations.

### Input Streams
The only supported operation that are supported on ServiceNow InputStreams is "read all bytes" via .writeTo.\
No other Java methods are supported, but the process is speed up by using a BufferedInputStream which is wrapping the ootb GlideSysAttachmentInputStream or GlideScriptableInputStream. Internally, this buffered stream is using blockwise reads and as such speeds up the whole processing reasonable.\
On BufferedInputStream we cannot use writeTo, but we can do a byte-wise read (.read) - block-wise is not supported.

### Output Streams
Several limitations also apply for OutputStreams. Creating attachments is only possible with the whole file in memory. This leads to the next challenge: Bytes from the inputstream need to be processed and then moved to the outputstream - unfortunately ServiceNow currently does not implement any memory transfer (e.g. Uint8Array.transfer is not yet available).

A binary copy script:
```javascript
var baos = new Packages.java.io.ByteArrayOutputStream();
new GlideSysAttachmentInputStream('<source_attachment_sys_id>').writeTo(baos);
var bytes = baos.toByteArray(); // this returns a Java Array of bytes (byte[])
// the global GlideSysAttachment has a byte[] overload
new GlideSysAttachment().write(targetAttGr, 'my_file_name.txt',  'application/octet-stream', bytes);
```

Testing results for processing a 2.3 MB file:

| InputStream | Buffer Size | Time (ms) |
| --- | --- | --- |
| Buffered (scoped) | 1024 | 7607 |
| Buffered (scoped) | 2048 | 7559 |
| Buffered (scoped) | 4096* | 7558 |
| Buffered (scoped) | 8192 | 7563 |
| Buffered (scoped) | 16384 | 7642 |
| Buffered (global) | 1024 | 7478 |
| Buffered (global) | 2048 | 7515 |
| Buffered (global) | 4096* | 7558 |
| Buffered (global) | 8192 | 7554 |
| Buffered (global) | 16384 | 7645 |
| ByteArray | 2.3MB | 9539 |

(*) this is the default configuration\
global = new GlideSysAttachmentInputStream('<attachment_sys_id>')\
scoped = new GlideSysAttachment().getContentStream('<attachment_sys_id>')

### PushbackInputStream
For faster file processing a JavaScript implementation of a PushbackInputStream (allows to putback bytes back to the stream).
This allows read the stream block wise, check if the multipart boundary is contained. If so processing can be stopped and the bytes which have belong to the next multipart element can be put back to the stream.\
Without this stream type, the processing speed is greatly reduced: 40.000 ms (+/- 150ms) - independent of the Stream and Buffer Size

### Conclusion
ServiceNow provides not scoped binary processing. Even with the global API it is limited and several workarounds (most significantly BufferedInputStream) are used to provide finally provide a working streaming API.