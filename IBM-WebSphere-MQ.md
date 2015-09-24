# Report
http://www-01.ibm.com/support/knowledgecenter/SSFKSJ_7.5.0/com.ibm.mq.dev.doc/q022870_.htm%23q022870___Report_messages

# MQMD
    Nota: MQLONG = 4 bytes

    struct tagMQMD {
    MQCHAR4   StrucId;           /* Structure identifier */
    MQLONG    Version;           /* Structure version number (4 bytes) */
    MQLONG    Report;            /* Options for report messages */
    MQLONG    MsgType;           /* Message type */
    MQLONG    Expiry;            /* Message lifetime */
    MQLONG    Feedback;          /* Feedback or reason code */
    MQLONG    Encoding;          /* Numeric encoding of message data */
    MQLONG    CodedCharSetId;    /* Character set identifier of message
                                    data */
    MQCHAR8   Format;            /* Format name of message data */
    MQLONG    Priority;          /* Message priority */
    MQLONG    Persistence;       /* Message persistence */
    MQBYTE24  MsgId;             /* Message identifier */
    MQBYTE24  CorrelId;          /* Correlation identifier */
    MQLONG    BackoutCount;      /* Backout counter */
    MQCHAR48  ReplyToQ;          /* Name of reply queue */
    MQCHAR48  ReplyToQMgr;       /* Name of reply queue manager */
    MQCHAR12  UserIdentifier;    /* User identifier */
    MQBYTE32  AccountingToken;   /* Accounting token */
    MQCHAR32  ApplIdentityData;  /* Application data relating to
                                    identity */
    MQLONG    PutApplType;       /* Type of application that put the
                                    message */
    MQCHAR28  PutApplName;       /* Name of application that put the
                                    message */
    MQCHAR8   PutDate;           /* Date when message was put */
    MQCHAR8   PutTime;           /* Time when message was put */
    MQCHAR4   ApplOriginData;    /* Application data relating to origin */
    MQBYTE24  GroupId;           /* Group identifier */
    MQLONG    MsgSeqNumber;      /* Sequence number of logical message
                                    within group */
    MQLONG    Offset;            /* Offset of data in physical message
                                    from start of logical message */
    MQLONG    MsgFlags;          /* Message flags */
    MQLONG    OriginalLength;    /* Length of original message */
    };


# MQFB_* (Feedback Values)
    MQFB_NONE	0	X'00000000'
    MQFB_SYSTEM_FIRST	1	X'00000001'
    MQFB_QUIT	256	X'00000100'
    MQFB_EXPIRATION	258	X'00000102'
    MQFB_COA	259	X'00000103'
    MQFB_COD	260	X'00000104'
    MQFB_CHANNEL_COMPLETED	262	X'00000106'
    MQFB_CHANNEL_FAIL_RETRY	263	X'00000107'
    MQFB_CHANNEL_FAIL	264	X'00000108'
    MQFB_APPL_CANNOT_BE_STARTED	265	X'00000109'
    MQFB_TM_ERROR	266	X'0000010A'
    MQFB_APPL_TYPE_ERROR	267	X'0000010B'
    MQFB_STOPPED_BY_MSG_EXIT	268	X'0000010C'
    MQFB_ACTIVITY	269	X'0000010D'
    MQFB_XMIT_Q_MSG_ERROR	271	X'0000010F'
    MQFB_PAN	275	X'00000113'
    MQFB_NAN	276	X'00000114'
    MQFB_STOPPED_BY_CHAD_EXIT	277	X'00000115'
    MQFB_STOPPED_BY_PUBSUB_EXIT	279	X'00000117'
    MQFB_NOT_A_REPOSITORY_MSG	280	X'00000118'
    MQFB_BIND_OPEN_CLUSRCVR_DEL	281	X'00000119'
    MQFB_MAX_ACTIVITIES	282	X'0000011A'
    MQFB_NOT_FORWARDED	283	X'0000011B'
    MQFB_NOT_DELIVERED	284	X'0000011C'
    MQFB_UNSUPPORTED_FORWARDING	285	X'0000011D'
    MQFB_UNSUPPORTED_DELIVERY	286	X'0000011E'
    MQFB_DATA_LENGTH_ZERO	291	X'00000123'
    MQFB_DATA_LENGTH_NEGATIVE	292	X'00000124'
    MQFB_DATA_LENGTH_TOO_BIG	293	X'00000125'
    MQFB_BUFFER_OVERFLOW	294	X'00000126'
    MQFB_LENGTH_OFF_BY_ONE	295	X'00000127'
    MQFB_IIH_ERROR	296	X'00000128'
    MQFB_NOT_AUTHORIZED_FOR_IMS	298	X'0000012A'
    MQFB_IMS_ERROR	300	X'0000012C'
    MQFB_IMS_FIRST	301	X'0000012D'
    MQFB_IMS_LAST	399	X'0000018F'
    MQFB_CICS®_INTERNAL_ERROR	401	X'00000191'
    MQFB_CICS_NOT_AUTHORIZED	402	X'00000192'
    MQFB_CICS_BRIDGE_FAILURE	403	X'00000193'
    MQFB_CICS_CORREL_ID_ERROR	404	X'00000194'
    MQFB_CICS_CCSID_ERROR	405	X'00000195'
    MQFB_CICS_ENCODING_ERROR	406	X'00000196'
    MQFB_CICS_CIH_ERROR	407	X'00000197'
    MQFB_CICS_UOW_ERROR	408	X'00000198'
    MQFB_CICS_COMMAREA_ERROR	409	X'00000199'
    MQFB_CICS_APPL_NOT_STARTED	410	X'0000019A'
    MQFB_CICS_APPL_ABENDED	411	X'0000019B'
    MQFB_CICS_DLQ_ERROR	412	X'0000019C'
    MQFB_CICS_UOW_BACKED_OUT	413	X'0000019D'
    MQFB_PUBLICATIONS_ON_REQUEST	501	X'000001F5'
    MQFB_SUBSCRIBER_IS_PUBLISHER	502	X'000001F6'
    MQFB_MSG_SCOPE_MISMATCH	503	X'000001F7'
    MQFB_SELECTOR_MISMATCH	504	X'000001F8'
    MQFB_IMS_NACK_1A_REASON_FIRST	600	X'00000258'
    MQFB_IMS_NACK_1A_REASON_LAST	855	X'00000357'
    MQFB_SYSTEM_LAST	65535	X'0000FFFF'
    MQFB_APPL_FIRST	65536	X'00010000'
    MQFB_APPL_LAST	999999999	X'3B9AC9FF'
