**Business Message Envelope/SBDH**: Peppol Business Message Envelope specification [SBDH v2.0.1](https://docs.peppol.eu/edelivery/envelope/Peppol-EDN-Business-Message-Envelope-2.0.1-2023-08-17.pdf) is basic building block or supporting specification of Peppol Reporting. This will be used to pass C1 Country code from C2 to C3 via SBDH header (_StandardBusinessDocumentHeader/BusinessScope/Scope[Type=”COUNTRY_C1”]_). 
Oxalis is supporting this specification since version [Oxalis 6.1.1](https://github.com/OxalisCommunity/oxalis/releases/tag/v6.1.1)/[ Oxalis-AS4 6.1.1](https://github.com/OxalisCommunity/Oxalis-AS4/releases/tag/v6.1.1)

**Reporting Specification**: Peppol “[Transaction Statistics Reporting](https://docs.peppol.eu/edelivery/specs/reporting/tsr/)” specification v1.0.1 and Peppol “[End User Statistics Reporting](https://docs.peppol.eu/edelivery/specs/reporting/eusr/)” specification v1.1.0 will be mandatory from 1st January 2024 (2024-01-01).

To support Peppol Reporting, Peppol AP/SP need to perform following activities:

* Data Gathering or Collection
* Data Preparation or Aggregation 
* Report Validation
* Data Transmission

**Data Gathering or Collection**: Input required to implement peppol reporting i.e., “data gathering/collection” is available either in SBDH header or AS4 transmission message except C4 country code. AP/SP must store all relevant information of Peppol incoming and outgoing messages. Historically AP/SPs developed their own way to store transaction data which they used to report transactions to Peppol Authority. Originally Oxalis did provided support for storing Transaction statistics, but it was later moved to legacy component and no longer maintained.  
 
For data collection, we need data storage so that this data can be used for data aggregation during report generation process. Best way to store data is to store it in some relational or NoSQL database. There are plenty of options here: Oracle, MS SQL Server, MySQL, H2 database, MongoDB etc… 

SP/AP can capture data from SBDH & AS4 message transmission by creating Oxalis plugin and store required information in the database of choice.

**Data collection fields/column**: 
1. “**ExchangeTime**”:  Message exchange time in UTC, precision up to second – Available in AS4 Transmission message “_eb:UserMessage/eb:MessageInfo/eb:Timestamp_” – Column/Field used in both TSR, EUSR
1. “**Direction**”: Direction of exchange (incoming or outgoing) – Column/Field used in both TSR, EUSR
1. “**C2SeatID**”: Peppol Seat ID of C2 – “For outgoing (sending), C2SeatID can be extracted from the CN of the Peppol Service Provider certificate used for signing the AS4 message and for incoming (receiving), C2SeatID can be deduced from the Peppol signing certificate that is part of the received AS4 message (X.509 Certificate Subject CN value)” – Column/Field used in TSR only
1. “**C3SeatID**”: Peppol Seat ID of C3 – “For outgoing (sending), C3SeatID can be deduced from the Peppol certificate extracted from the SMP query, used for the encryption of the AS4 message” and incoming (receiving), C3SeatID is a constant value, typically extracted from the CN of the Peppol Service Provider certificate used for decrypting the received AS4 Message (X.509 Certificate Subject CN value) and for – Column/Field used in TSR only
1. “**DocType ID**”: Document Type ID of exchanged message – ”Available in AS4 User Message (_eb:UserMessage/eb:CollaborationInfo/eb:Action_) and in the SBDH :_StandardBusinessDocumentHeader/BusinessScope/Scope[Type=”DOCUMENTID”]_” – Column/Field  used in both TSR, EUSR
1. “**Process ID**”:  Process ID of exchanged message – ”Available in AS4 User Message: _eb:UserMessage/eb:CollaborationInfo/eb:Service(incl. @type)_ and in the SBDH: _StandardBusinessDocumentHeader/BusinessScope/Scope[Type=“PROCESSID”]_”– Column/Field  used in both TSR, EUSR
1. “**TransportProtocol**”: Transport Protocol used during exchange  – ”Default value peppol-transport-as4-v2_0” – Column/Field used in TSR only
1. “**C1Country**”: The Country code of Sender End User –  ”Available in SBDH header _StandardBusinessDocumentHeader/BusinessScope/Scope[Type=”COUNTRY_C1”] _” – Column/Field used in both TSR, EUSR
1. “**C4Country**”: The Country code of Receiver End User – ”There is no “field” in the transmitted data to hold the C4 country code, C3 must retrieved it from SP based on its KYC. If the specific Receiver has a Business Card for the Peppol Directory, then the Country Code required for reporting should match the Country Code of the Business Card” – Column/Field  used in both TSR, EUSR
1. “**End User ID**”: This is implementation specific to each Service Provider and used to aggregate data - Column/Field used in EUSR only

**Data Preparation or Aggregation**:
For specific reporting period(i.e., from 1st till last day of month), SP need to prepare data by aggregating it.  Data aggregation feature is solely dependent on database that SP is/will be using. 

**Report Validation**:
Validation of any document was never ever part of Oxalis codebase. 
Oxalis Community/Maintainer took strategic decision in the past that Oxalis will Not provide validation support and SP must rely on their own way of validating outgoing documents. 
So, it is out of scope at this moment, unless OMT decide to support this in near future. 

**Data Transmission**:
Oxalis 6.1.1 and Oxalis-AS4 6.1.1 support sending both EUSR and TSR  from SP AP to OO AP


**Reference**: 
* Peppol Reporting – Guideline for Service Providers : https://docs.peppol.eu/edelivery/changelog/2023-08/2023-08-20%20Peppol%20Reporting%20-%20SP%20Guideline%20v2.0.pdf 
* Webinar – EUSR: https://openpeppol.atlassian.net/wiki/spaces/EDNCC/pages/3156475905/2023.09.19+Webinar+reporting+specifications
* TSR BIS Specification: https://docs.peppol.eu/edelivery/specs/reporting/tsr/bis/
* EUSR BIS Specification: https://docs.peppol.eu/edelivery/specs/reporting/eusr/bis/
* Peppol Business Message Envelope specification: https://docs.peppol.eu/edelivery/envelope/Peppol-EDN-Business-Message-Envelope-2.0.1-2023-08-17.pdf 
* eDelivery Specification: https://docs.peppol.eu/edelivery/
* eDEC Code Lists: https://docs.peppol.eu/edelivery/codelists/index.html
