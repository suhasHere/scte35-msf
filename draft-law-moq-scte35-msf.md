---
title: "SCTE-35 Packaging for MOQT Streaming Format"
category: info
docname: draft-law-moq-scte35-msf-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Applications and Real-Time"
workgroup: "Media Over QUIC"
keyword:
 - MoQ
 - MSF
 - SCTE-35
 - Ad Insertion
venue:
  group: "Media Over QUIC"
  type: "Working Group"
  mail: "moq@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/moq/"

author:
  -
    fullname: Will Law
    organization: Akamai
    email: wilaw@akamai.com
  -
    fullname: Suhas Nandakumar
    organization: Cisco
    email: snandaku@cisco.com

normative:
  MSF: I-D.draft-ietf-moq-msf
  JSON: RFC8259
  SCTE35:
    title: "ANSI/SCTE 35 2024, Digital Program Insertion Cueing Message"
    date: 2024
    target: https://www.scte.org/standards/library/catalog/scte-35/
  BASE64: RFC4648

--- abstract

This document specifies the JSON packaging format for delivering SCTE-35
digital program insertion cueing messages as event timeline tracks within
the MOQT Streaming Format (MSF).

--- middle

# Introduction

This document defines how SCTE-35 {{SCTE35}} messages are packaged for
delivery over MSF {{MSF}} event timelines using the `urn:scte:scte35:2013:bin`
and `urn:scte:scte35:2013:xml` event types.

SCTE-35 is the industry standard for signaling ad insertion opportunities,
program boundaries, and content segmentation in digital video streams. It is
widely used in broadcast television, cable systems, and streaming services to
enable dynamic ad insertion and content replacement.

MSF provides event timeline tracks ({{MSF, Section 11}}) as a mechanism for
delivering time-synchronized metadata alongside media content. This specification
bridges these two by defining a JSON-based packaging format that enables SCTE-35
signals to be delivered through the MSF event timeline infrastructure, allowing
receivers to perform ad insertion decisions synchronized with media playback.

# Overview

## Mapping SCTE-35 to MSF Event Timelines

SCTE-35 messages are delivered as an MSF event timeline track, which is a
specialized track type designed for time-synchronized metadata (see
{{MSF, Section 11}}). The mapping works as follows:

* **Track Declaration**: An SCTE-35 event track is declared in the MSF catalog
  with `packaging` set to `eventtimeline` ({{MSF, Section 5.3.3}}) and `eventType`
  set to either `urn:scte:scte35:2013:bin` or `urn:scte:scte35:2013:xml`
  ({{MSF, Section 5.3.4}}).

* **Message Packaging**: Each SCTE-35 message is converted to a JSON object and
  included in the event timeline's `data` field. The message's splice time
  determines its position in the timeline using the `m` (media time) index
  reference.

* **Timeline Synchronization**: The event timeline track declares a dependency
  on the video track it accompanies via the `depends` attribute
  ({{MSF, Section 5.3.14}}), enabling receivers to process splice points
  synchronized with video playback.

* **MOQT Object Structure**: Following MSF event timeline conventions
  ({{MSF, Section 11.2}}), each MOQT Group begins with an independent object
  containing accumulated message history, allowing subscribers joining
  mid-stream to receive pending splice events.

## Carriage within MOQT

SCTE-35 event tracks are carried as standard MSF event timeline tracks within
MOQT. The track shares the same namespace as the associated media content and
is listed in the catalog's `tracks` array. Subscribers receive SCTE-35 data by
subscribing to the event timeline track, which delivers messages synchronized
to media presentation timestamps.

The SCTE-35 track MAY be encrypted using the content protection mechanisms
defined in {{MSF, Section 4.4}} when confidentiality is required.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Event Types {#event-types}

This specification defines two event types for carrying SCTE-35 messages:

| Event Type                 | Description                              |
|:===========================|:=========================================|
| urn:scte:scte35:2013:bin   | SCTE-35 message with base64-encoded binary |
| urn:scte:scte35:2013:xml   | SCTE-35 message with XML representation  |

Publishers SHOULD use the binary format (`urn:scte:scte35:2013:bin`) for
efficiency unless receivers specifically require the XML format for
processing or debugging purposes.

# Message Structure {#message-structure}

Each SCTE-35 message is mapped to an MSF event timeline record as defined in
{{MSF, Section 11.1}}. The record uses the `m` (media time) index reference
to indicate the splice point, and the `data` field contains a JSON object
with the message content.

## Common Fields {#common-fields}

The `data` object contains the following common fields:

| Field          | Type    | Required | Description                        |
|:===============|:========|:=========|:===================================|
| type           | String  | Yes      | SCTE-35 splice command type        |
| eventId        | Number  | Yes      | Splice event identifier            |
| outOfNetwork   | Boolean | No       | True for ad break start            |
| duration       | Number  | No       | Duration in milliseconds           |
| upid           | Object  | No       | Unique program identifier          |
| bin            | String  | Cond.    | Base64-encoded SCTE-35 binary      |
| xml            | String  | Cond.    | XML representation of message      |

The `bin` field is REQUIRED when using the `urn:scte:scte35:2013:bin` event type.
The `xml` field is REQUIRED when using the `urn:scte:scte35:2013:xml` event type.

## Splice Command Types {#splice-commands}

The `type` field indicates the SCTE-35 splice command. Common values include:

| Type               | Description                                    |
|:==================|:===============================================|
| splice_null       | Heartbeat message                              |
| splice_insert     | Splice point for ad insertion                  |
| time_signal       | Time reference with segmentation descriptors   |
| bandwidth_reservation | Bandwidth reservation for splice           |
| private_command   | User-defined private command                   |

## UPID Object {#upid-object}

The optional `upid` (Unique Program Identifier) object provides content
identification:

| Field      | Type   | Description                              |
|:===========|:=======|:=========================================|
| type       | Number | UPID type as defined in SCTE-35          |
| typeName   | String | Human-readable type name                 |
| value      | String | UPID value                               |

Common UPID types include:

| Type | Name       | Description                               |
|:=====|:===========|:==========================================|
| 0x01 | UserDefined| User-defined identifier                   |
| 0x03 | AdID       | Ad-ID from Advertising Digital ID LLC     |
| 0x06 | ISAN       | International Standard Audiovisual Number |
| 0x09 | ADI        | CableLabs ADI identifier                  |
| 0x0C | MPU        | Managed Private UPID                      |

## Segmentation Descriptor {#segmentation-descriptor}

For `time_signal` messages, the `data` object MAY include segmentation
descriptor information:

| Field              | Type   | Description                          |
|:==================|:=======|:=====================================|
| segmentationType   | Number | Segmentation type ID                 |
| segmentationTypeId | String | Human-readable type name             |
| segmentNum         | Number | Segment number                       |
| segmentsExpected   | Number | Total expected segments              |
| subSegmentNum      | Number | Sub-segment number                   |
| subSegmentsExpected| Number | Total expected sub-segments          |

Common segmentation types include:

| ID   | Name                        | Description                    |
|:=====|:============================|:===============================|
| 0x10 | Program Start               | Start of a program             |
| 0x11 | Program End                 | End of a program               |
| 0x22 | Provider Ad Start           | Start of provider advertisement|
| 0x23 | Provider Ad End             | End of provider advertisement  |
| 0x30 | Provider Placement Opp Start| Start of ad opportunity        |
| 0x31 | Provider Placement Opp End  | End of ad opportunity          |
| 0x34 | Break Start                 | Start of a break               |
| 0x35 | Break End                   | End of a break                 |

# Event Timeline Track Structure {#track-structure}

An SCTE-35 event timeline track follows the structure defined in
{{MSF, Section 11.2}} for event timeline track updating:

* The first MOQT Object in each MOQT Group MUST be independent and contain
  all accumulated message records that are still relevant (i.e., splice
  events that have not yet completed). This allows subscribers joining at
  any group boundary to receive pending splice information.

* Subsequent Objects within the same Group MAY contain incremental updates
  with only new message records.

The event timeline uses the `m` (media presentation timestamp) index reference
for all message records, as this provides the most direct synchronization with
video playback.

# Examples {#examples}

## Splice Insert Example

The following shows an SCTE-35 splice_insert message signaling a 30-second
ad break at the 2-minute mark:

~~~json
[
    {
        "m": 120000,
        "data": {
            "type": "splice_insert",
            "eventId": 12345,
            "outOfNetwork": true,
            "duration": 30000,
            "bin": "/DA0AAAAAAAA///wBQb+AAAAAH4AKAImQ1VFSQAAAAn//wAAA"
        }
    }
]
~~~

The ad break return (splice back to main content) at the 2:30 mark:

~~~json
[
    {
        "m": 150000,
        "data": {
            "type": "splice_insert",
            "eventId": 12345,
            "outOfNetwork": false
        }
    }
]
~~~

## Time Signal with Segmentation Descriptor

A time_signal message indicating the start of a placement opportunity:

~~~json
[
    {
        "m": 300000,
        "data": {
            "type": "time_signal",
            "eventId": 67890,
            "segmentationType": 48,
            "segmentationTypeId": "Provider Placement Opportunity Start",
            "duration": 60000,
            "upid": {
                "type": 9,
                "typeName": "ADI",
                "value": "SIGNAL:opportunity123"
            },
            "bin": "/DBhAAAAAAAA///wBQb+AAC7LwBLAh..."
        }
    }
]
~~~

## Complete Timeline Example

A complete event timeline showing multiple events:

~~~json
[
    {
        "m": 0,
        "data": {
            "type": "time_signal",
            "eventId": 1,
            "segmentationType": 16,
            "segmentationTypeId": "Program Start"
        }
    },
    {
        "m": 120000,
        "data": {
            "type": "splice_insert",
            "eventId": 100,
            "outOfNetwork": true,
            "duration": 30000,
            "bin": "/DA0AAAAAAAA///wBQb+AAAAAH4AKA..."
        }
    },
    {
        "m": 150000,
        "data": {
            "type": "splice_insert",
            "eventId": 100,
            "outOfNetwork": false
        }
    },
    {
        "m": 600000,
        "data": {
            "type": "time_signal",
            "eventId": 2,
            "segmentationType": 17,
            "segmentationTypeId": "Program End"
        }
    }
]
~~~

# Catalog Declaration {#catalog-declaration}

An SCTE-35 event track is declared in the MSF catalog following the track
object structure defined in {{MSF, Section 5.3}}. The following fields are
particularly relevant:

* `packaging`: MUST be set to `eventtimeline` ({{MSF, Section 5.3.3}})
* `eventType`: MUST be set to `urn:scte:scte35:2013:bin` or
  `urn:scte:scte35:2013:xml` ({{MSF, Section 5.3.4}})
* `depends`: SHOULD list the video track(s) this event track accompanies
  ({{MSF, Section 5.3.14}})
* `mimeType`: SHOULD be set to `application/json` ({{MSF, Section 5.3.17}})

Example catalog track declaration:

~~~json
{
    "name": "scte35",
    "packaging": "eventtimeline",
    "eventType": "urn:scte:scte35:2013:bin",
    "mimeType": "application/json",
    "isLive": true,
    "depends": ["video"]
}
~~~

The `depends` attribute establishes a relationship between the SCTE-35 track
and the video track it accompanies, enabling receivers to properly synchronize
splice point processing with video playback.

# Receiver Processing {#receiver-processing}

Receivers processing SCTE-35 event timeline tracks SHOULD:

1. Parse the JSON event records and extract the splice information.

2. Use the `m` timestamp to schedule splice processing relative to media
   playback.

3. When `outOfNetwork` is true, prepare for content replacement (ad insertion).

4. Use the `duration` field to determine the expected length of the splice.

5. When `outOfNetwork` is false or a matching end event is received, return
   to the main content.

6. Optionally use the `bin` field to process the full SCTE-35 binary for
   additional information not represented in the JSON fields.

Receivers MAY implement local ad decision services (ADS) that use the SCTE-35
information to select and insert appropriate advertisements.

# Security Considerations

## Message Validation

Implementations MUST validate SCTE-35 messages before processing to prevent
attacks. Receivers SHOULD:

* Validate that the `type` field contains a recognized splice command type
* Verify that `eventId` values are within expected ranges
* Check that `duration` values are reasonable for the content type
* Validate base64 encoding of the `bin` field before decoding
* Limit the size of event timeline payloads to prevent denial-of-service

## Content Protection

When SCTE-35 signals carry commercially sensitive information (e.g., ad
inventory details, program boundaries), the event timeline track MAY be
encrypted using the mechanisms defined in {{MSF, Section 4.4}}.

## Privacy Considerations

SCTE-35 messages may contain information about viewing patterns when
correlated with other data. Implementations that log or transmit SCTE-35
data SHOULD consider privacy implications and apply appropriate data
handling practices.

# IANA Considerations

This document requests registration of two event types in the "MSF Event
Timeline Types" registry established by {{MSF, Section 14.2}}:

| Event Type                | Description                | Specification |
|:==========================|:===========================|:==============|
| urn:scte:scte35:2013:bin  | SCTE-35 binary format      | this document |
| urn:scte:scte35:2013:xml  | SCTE-35 XML format         | this document |

--- back

# Acknowledgments
{:numbered="false"}

Thanks to the MoQ working group and the SCTE standards community.

# Example: Full Catalog with SCTE-35 Track
{:numbered="false"}

The following shows a complete MSF catalog including video, audio, and
SCTE-35 event tracks:

~~~json
{
    "version": 1,
    "streamingFormat": "msf",
    "streamingFormatVersion": "0.1",
    "tracks": [
        {
            "name": "video",
            "packaging": "cmaf",
            "mimeType": "video/mp4",
            "codec": "avc1.64001f",
            "width": 1920,
            "height": 1080,
            "bitrate": 5000000,
            "framerate": 30,
            "isLive": true
        },
        {
            "name": "audio",
            "packaging": "cmaf",
            "mimeType": "audio/mp4",
            "codec": "mp4a.40.2",
            "samplerate": 48000,
            "channelConfig": "stereo",
            "bitrate": 128000,
            "isLive": true,
            "depends": ["video"]
        },
        {
            "name": "scte35",
            "packaging": "eventtimeline",
            "eventType": "urn:scte:scte35:2013:bin",
            "mimeType": "application/json",
            "isLive": true,
            "depends": ["video"]
        }
    ]
}
~~~
