
## New Classes

- Introduce VideoFormat

descripe the pixel format and pixel layout. bpp, channels, bppc. The values are from AVPixFmtDescriptor. Cache the values after format change.

- Frame

stores decoded data and data layout. bits(channel) to get data ptr, bytesPerLine(channel) to get line size.

metaData() to get user defined extra informations

- VideoFrame

subclass of Frame. contains data and information for each channel(i.e. plane). bytesPerLine(channel) and some other api need VideoFormat. 

## API Changes

decode() filter.process() and AVOutput.write() use parameter _XXXFrame_ instead of QByteArray. Thus we can deal with non-RGB formats. Also we can use Frame.metaData

imageconverter only convert before a frame about to be sent, the result data replaces data in Frame


seek(), position(): the real value, not normalized

signals when parameters change



## New Features

- HWA

- Subtitle

- Multi Renderer

- Filters, including libavfilter

- Custome decoders
