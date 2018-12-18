Darwin V16 is the next version of the NRE Darwin pushport feed which has an updated schema to the original one thats been running for a few years and is now due to become available in early 2019. This new version has additional data in it and has brought the open data feed back in line with the latest version of Darwin which went live in Dec 2018.

This page shows how to use the uktransport docker image to aid in developing against the new schema's before it goes live.

# Preamble
As this is based on my architecture, you'll need the following setup:
* RabbitMQ server setup - I've got a dedicated instance running for this in a docker container so it won't affect the live system.
* Downloaded the sample data from https://rdg.opendata.opentraintimes.com/ and extracted the contents into a directory
* Downloaded the XSD's from https://wiki.openraildata.com/index.php/Darwin:Push_Port_XML_Schemas

The XSD's are not used here but you'll need them to know whats going on ;-)

The sample v16 data from opentraintimes consists of 2 snapshot files and a series of pushport files. For now we are only interested in the pushport files.

Each file is named pushportYYYYMMDDHH0000.log and contains 1 hours worth of messages. Each message is delimited by an STX (0x02), ETX (0x03) byte with the xml message within those two markers. Anything outside of the markers should be ignored.

The sample data ranges from 2018 Nov 20 15:00 to Nov 22 06:59.
