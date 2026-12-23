---
title: "WebTransport over WebSocket"
abbrev: "WebTransport-WS"
category: std

docname: draft-richter-webtransport-websocket-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date: {DATE}
#consensus: true
v: 3
ipr: trust200902
area: art
workgroup: webtrans
keyword:
 - Internet-Draft
#venue:
#  group: WG
#  type: Working Group
#  mail: WG@example.com
#  arch: https://example.com/WG
#  github: martenrichter/draft-ietf-webtransport-websocket
#  latest: https://example.com/LATEST

author:
 -
    fullname: Marten Richter
    organization: Technische Universität Berlin
    email: marten.richter@tu-berlin.de

normative:
  OVERVIEW: I-D.ietf-webtrans-overview
  WEBTRANSPORT-H3: I-D.ietf-webtrans-http3-17
  WEBTRANSPORT-H2: I-D.ietf-webtrans-http2-16
  HTTP: RFC9110
  CAPSULE: RFC9297
  WEBSOCKET: RFC6455
  WEBSOCKET-H2: RFC8441

informative:
  DATAGRAM: RFC9221


--- abstract

WebTransport {{OVERVIEW}}, a protocol framework within the Web security model, empowers Web clients to initiate secure multiplexed transport for low-level client-server interactions with remote servers.
This document outlines a protocol, based on WebSocket {{WEBSOCKET}}, offering WebTransport capabilities similar to the HTTP/2 variant {{WEBTRANSPORT-H2}}. It serves as an alternative when UDP-based protocols are inaccessible, and the client environment exclusively supports WebSocket {{WEBSOCKET}}.

--- middle

# Introduction

WebTransport {{OVERVIEW}} is designed to facilitate communication for Web clients over HTTP/3 {{?HTTP3=RFC9114}}, leveraging QUIC {{?QUIC=RFC9000}} semantics with streams or datagrams {{DATAGRAM}}. In cases where UDP-based traffic is restricted, HTTP/2 protocol {{WEBTRANSPORT-H2}} serves as an alternative built solely on HTTP semantics.

Both {{WEBTRANSPORT-H2}} and {{WEBTRANSPORT-H3}} variants require a native WebClient implementation due to the usual unavailability of plain UDP and TCP/IP socket access for scripts within WebClients.

This document defines a protocol that can be implemented on the WebClient using available scripting languages without altering the WebClient's native code.
It uses the widespread WebSocket protocol as the base without modification.
However, a direct implementation in a WebClient is possible.

The protocol utilizes capsule semantics derived from {{WEBTRANSPORT-H2}} and translates them into WebSocket frames. By relying on WebSockets, intermediates such as proxies
unaware of WebTransports can also apply application-layer processing.

An implementation should support both WebSocket over HTTP/1.1 and HTTP/2.
The server should incorporate WebTransport flow control constraints and capsule processing into its WebSocket parser code. Therefore, using unmodified existing WebSocket code is not recommended.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

The document follows the terminology defined in {{Section 1.2 of OVERVIEW}}.

# Protocol Overview

WebTransport servers are identified by an HTTPS URI per {{Section 4.2.2 of HTTP}}.

The protocol uses {{WEBTRANSPORT-H2}} semantics with the following modifications.

## Connection, version negotiation and application level protocol
The WebSocket connection is established according to {{Section 4 of WEBSOCKET}} or {{WEBSOCKET-H2}}.

When a WebSocket connection is established, both the client and server select the WebTransport-WebSocket protocol by setting |Sec-WebSocket-Protocol| {{Section 1.9 of WEBSOCKET}} to the supported versions. The protocol names follow the scheme "webtransport_VERSIONNAME" or additionally "webtransport_VERSIONNAME_APPLICATIONLEVELPROTOCOL", where VERSIONNAME identifies the particular protocol version and APPLICATIONLEVELPROTOCOL an application-level protocol. Because the underscore ("_") character is reserved as a delimiter for future extensions, neither VERSIONNAME nor APPLICATIONLEVELPROTOCOL may contain underscores. In accordance with {{Section 4.1 of WEBSOCKET}}, the entire subprotocol value (including APPLICATIONLEVELPROTOCOL) MUST consist only of valid HTTP token characters. For this protocol version, VERSIONNAME would be "kDraft7" and the |Sec-WebSocket-Protocol| field would include "webtransport_kDraft7" or additionally "webtransport_kDraft7_application-level-protocol" for an application-level protocol "application-level-protocol".
The application level protocol is the same available protocol handled via `WT-Available-Protocols` and `WT-Protocol`  described in {{Section 3.4 of WEBTRANSPORT-H2}} and {{Section 3.4 of WEBTRANSPORT-H3}}.
The protocol negotiation follows the procedures as described in {{Section 4.1 of WEBSOCKET}} and {{Section 4.2.2 of WEBSOCKET}}.
Protocol extensions MUST NOT be negotiated.

## Data framing
The protocol uses the data frames as defined in {{Section 5 of WEBSOCKET}}.
PING and PONG frame handling is not changed {{Section 5.5 of WEBSOCKET}}.

For closing a session, a CLOSE_WEBTRANSPORT_SESSION capsule followed by the CLOSE frame {{Section 5.5.1 of WEBSOCKET}} is sent.

Data Frames containing text are reserved for future use and MUST NOT be sent.
Binary Data Frames transport CAPSULE content defined in {{WEBTRANSPORT-H2}} and {{CAPSULE}}. Each WebSocket binary message carries exactly one CAPSULE. For details, refer to the next section {{capsule-frames}}. Their length is limited by WebTransport flow control, and a violation SHOULD lead to connection termination.
CONTINUATION frames are processed per {{WEBSOCKET}} specifications. Given the streaming nature of the content, partial DATA frames or CONTINUATION frames should be promptly forwarded to corresponding streams to reduce latency.

## Capsule frames
This protocol adopts the mechanisms and intrinsic elements outlined in {{WEBTRANSPORT-H2}}, which itself is constructed upon the CAPSULE protocol originating from {{CAPSULE}}.

A CAPSULE has the form in {{CAPSULE}}:

~~~
Capsule {
  Capsule Type (i),
  Capsule Length (i),
  Capsule Value (..),
}
~~~
where Capsule Type and Length are variable-length integers.
The Capsule Value represents the payload of the capsule, and its semantics are determined by the payload type.

In the context of WebTransport over WebSockets, CAPSULEs are substituted by binary DATA FRAMES of WebSockets, following the format:

~~~
WebSocketDataFrameCapsule {
  FrameHeader (..),
  PayloadData (..)
}
~~~
FrameHeader contains the first two bytes of the FRAME, and if present the extended payload length and masking key as defined in {{Section 5.2 of WEBSOCKET}}.
PayloadData is defined as:

~~~
PayloadData {
  Capsule Type (i),
  Capsule Value (..)
}
~~~
with the variable length integer Capsule Type and Capsule Value as in the CAPSULE protocol.

Capsule length can be calculated from the Payload Length as set in {{Section 5.2 of WEBSOCKET}}:

~~~
  Capsule Length = Payload Length - sizeof(Capsule Type),
~~~
as no Extension Data is allowed. If a CAPSULE is fragmented across an initial binary DATA frame and one or more CONTINUATION frames, Payload Length is the sum of the payload lengths of all frames in that WebSocket message.

Unknown CAPSULE types MUST be ignored in accordance with {{CAPSULE}}. A binary message that is too short to contain a complete variable-length integer Capsule Type is malformed and MUST result in connection termination.

## Replacement for SETTINGS

{{Section 3.2 of WEBTRANSPORT-H2}} requires sending a SETTINGS_WEBTRANSPORT_MAX_SESSIONS settings parameter. This is not required here, as the protocol type is negotiated using the
subprotocol mechanism of WebSockets and SETTINGS_WEBTRANSPORT_MAX_SESSIONS equal to 1 is assumed per WebSocket connection (HTTP/1.1) or stream (HTTP/2).
Subsections of {{Section 4.3 of WEBTRANSPORT-H2}} require sending initial SETTINGS for flow control. As SETTINGS are not accessible for the WebSocket protocol using the existing WebSocket interfaces, a replacement is required.

Therefore, immediately after the WebSocket handshake completes, both client and server MUST send all initial flow control values (Subsections of {{Section 4.3 of WEBTRANSPORT-H2}}) using the corresponding CAPSULES before sending any other capsules such as WT_STREAM or DATAGRAM capsules, and MUST receive the peer's initial flow control capsules before sending data governed by those limits.


# Implementation Status

The protocol is implemented in a [node.js package](https://github.com/fails-components/webtransport).

# Security Considerations

The security considerations of {{Section 10 of WEBSOCKET}} also apply here.
The last paragraph of {{Section 8 of WEBTRANSPORT-H2}} is equally applicable to this protocol.

# IANA Considerations

## WebSocket Subprotocol Name Registry

All possible subprotocol names following the format "webtransport_VERSION" and "webtransport_VERSION_SUBPROTOCOL", where VERSION is an alphanumeric string denoting the subprotocol version of this protocol and SUBPROTOCOL can be any application-level string, are added to the registry as domains for this protocol and its successors.

## WebTransport WebSocket Protocol Version Registry

This specification establishes a new IANA registry for WebTransport Protocol Version names, intended for use with the WebSocket WebTransport Protocol, in alignment with the principles outlined in {{!RFC8126}}.

As part of this registry, IANA manages the following information (similar to {{Section 11.6 of WEBSOCKET}} versions):

   Version String
      The version string name as part of the subprotocol defined in {{websocket-subprotocol-name-registry}} and {{connection-version-negotiation-and-application-level-protocol}}.  The value must only include alphanumeric characters.

   Reference
      The RFC requesting a new version number or a draft name with
      version number (see below).

   Status
      Either "Interim" or "Standard".  See below for a description.

  A version string can be either "Interim" or "Standard".

  A "Standard" version string is part of an RFC and identifies a major, stable version of the WebTransport-WebSocket protocol. The "IETF Review" IANA registration policy {{!RFC8126}} applies to "Standard" version strings.

  An Internet-Draft documents an "Interim" version string. Internet-Drafts help implementors to identify and interoperate with the WebTransport-WebSocket protocol,
  such as this draft. The "Expert Review" IANA registration policy {{!RFC8126}} applies to the "Interim" version strings. The initial Designated Experts need to be determined.

--- back

# Acknowledgments
{:numbered="false"}

Parts of the text were rephrased using ChatGPT. Portions of this document are based upon a modification of text parts from the underlying standards.
