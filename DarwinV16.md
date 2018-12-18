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

# Pushing messages to RabbitMQ

Here we will take the sample data and feed it into RabbitMQ so our services can consume them.

First launch an interactive instance of uktransport mounting the directory containing the sample data:

    cd sampleDirectory
    docker run -it --rm -w /work -v $(pwd):/src:ro area51/uktransport

As the data is in the past we first modify the data so that it is in the current date. We'll also just transform the data for Nov 21 as that's got a full day's worth of data:

Here the _current date_ is 2018 Dec 18

    for i in /src/pushport20181121*.log
    do
      b=$(basename $i | sed "s/20181121/20181218/g")
      echo $i $b
      sed -e "s/2018-11-21T/2018-12-18T/g" -e "s/20181121/20181218/g" $i >$b
    done

You should now have 24 new files in the work directory within the container.
