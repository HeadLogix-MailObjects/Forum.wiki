# RequestCMOperation Web Method Reference

This document outlines the fields for `mReq` and `CMLoadItem` objects used in the `RequestCMOperation` web method. Both objects are present in the SOAP Request and Response envelopes, so their schema direction is fundamentally **Input / Output** (though some fields may functionally serve strictly as outputs, such as error messages and base64 generated images).

## Understanding "Default" Enum Values

Several fields within the `mReq` and `CMLoadItem` objects utilize enumerations that include a `Default` (or `DEFAULT`) option. 

Passing `Default` acts as a **passthrough command** to the server. It instructs the API to ignore the payload value for that specific field and instead fallback to the pre-configured account or system-level settings associated with your `LicenseID` or `ClientID`.

**The Fallback Logic:**
1. **If `Default` is passed (or the field is omitted):** The server processes the request using your established account preferences.
2. **If a specific Enum is passed (e.g., `High`, `PDF`, `SIZE_10`):** The server overrides your account preferences for this specific transaction and strictly enforces the requested value.

### Examples in Practice:

* **`MethodPaymentType`:** * If set to `Default`, the server will charge the postage to the primary payment method configured on your account. 
  * If set to `PCPostage`, it will explicitly force the transaction through the PC Postage gateway, overriding your standard account settings.
* **`EnvelopeTypeID`:** * Passing `DEFAULT` allows the server to automatically calculate the best envelope size based on routing rules. 
  * Passing `SIZE_6X9` forces the rendering engine to strict 6x9 dimensions regardless of the template's standard behavior.

## `mReq` Fields

| Name Field | Type | Direction |
| :--- | :--- | :--- |
| `CMLoadItems` | Array of CMLoadItem | Input / Output |
| `LoadType` | Enum (`NotSet`, `Create`, `Search`, `Validate`, `Queue`, `Release`, `BarCode`, `Tracking`, `Label`, `Void`, `TrackingLastEvent`, `Postage`) | Input |
| `ProcessMessage` | string | Output |
| `ShipID` | int | Input / Output |
| `RequestID` | int | Input / Output |
| `PCPostageInd` | boolean | Input / Output |
| `DraftInd` | boolean | Input |
| `ErrorInd` | boolean | Output |
| `RetunFullListWhenErrorRaised` | boolean | Input |
| `MethodPaymentType` | Enum (`Default`, `PermitSystem`, `FederalAgency`, `PCPostage`, `SmartMeter`, `OtherMeter`, `Stamps`) | Input / Output |
| `BarcodeTransparentBackColorInd` | boolean | Obsoleted |
| `IMbOCRFontInd` | boolean | Obsoleted |
| `JsonResponseInd` | boolean | Input |
| `JsonResponse` | string | Output |

<br>

## `CMLoadItem` Fields

| Name Field | Type | Direction |
| :--- | :--- | :--- |
| `ClientArticleID` | string | Input / Output |
| `ShippingID` | int | Input / Output |
| `ShipTypeID` | int | Input / Output |
| `TemplateID` | int | Input / Output |
| `TrackingNo` | string | Input / Output |
| `ClientID` | string | Input / Output |
| `CustomerRefNo` | string | Input / Output |
| `EmailAdrs` | string | Obsoleted |
| `MailerDocName` | string | Input / Output |
| `ToName` | string | Input / Output |
| `ToFirm` | string | Input / Output |
| `ToAddress1` | string | Input / Output |
| `ToAddress2` | string | Input / Output |
| `ToCity` | string | Input / Output |
| `ToState` | string | Input / Output |
| `ToZip5` | string | Input / Output |
| `ToZip4` | string | Input / Output |
| `ToPostalCode` | string | Input / Output |
| `WeightInOunces` | int | Obsoleted |
| `PostageAmt` | decimal | Input / Output |
| `CertifiedFee` | decimal | Input / Output |
| `RtnReceiptAmt` | decimal | Input / Output |
| `RestrictedAmt` | decimal | Input / Output |
| `hRefLink` | string | Obsoleted |
| `ReleaseInd` | boolean | Input / Output |
| `WaiverOfSigInd` | boolean | Obsoleted |
| `AdrsServReqInd` | boolean | Obsoleted |
| `RestrictedInd` | boolean | Input / Output |
| `CMMessage` | string | Output |
| `UserID` | int | Input / Output |
| `UserName` | string | Input / Output |
| `BarCodeImage` | base64Binary | Output |
| `UploadDocument` | base64Binary | Input / Output |
| `FileTypeID` | int | Input / Output |
| `ImageName` | string | Obsoleted |
| `ImageLocalPath` | string | Obsoleted |
| `ImageOriginalSize` | long | Obsoleted |
| `ImageDisplayName` | string | Obsoleted |
| `ImageTitle` | string | Obsoleted |
| `ImageSubject` | string | Obsoleted |
| `ImageComments` | string | Obsoleted |
| `ImageCategory` | string | Obsoleted |
| `ImageKeywords` | string | Obsoleted |
| `NoPages` | int | Input / Output |
| `ImgXMLDataSource` | base64Binary | Obsoleted |
| `Duplex` | boolean | Input / Output |
| `NoERRInd` | boolean | Input / Output |
| `MailTodayInd` | boolean | Input / Output |
| `RetEnvInd` | boolean | Input / Output |
| `RetEnvTypeID` | int | Input / Output |
| `RetEnvToName` | string | Input / Output |
| `RetEnvToFirm` | string | Input / Output |
| `RetEnvToAddress1` | string | Input / Output |
| `RetEnvToAddress2` | string | Input / Output |
| `RetEnvToCity` | string | Input / Output |
| `RetEnvToState` | string | Input / Output |
| `RetEnvToZip5` | string | Input / Output |
| `RetEnvToZip4` | string | Input / Output |
| `IMbTypeID` | Enum (`NO_IMB`, `IMB_WITHOUT_RECIPIENT_ADDRESS`, `IMB_WITH_RECIPIENT_ADDRESS`, `IMB_WITH_RECIPIENT_ADDRESS_ON_ABOVE`) | Obsoleted |
| `IMbImage` | base64Binary | Output |
| `IMbNo` | string | Output |
| `EnvelopeTypeID` | Enum (`DEFAULT`, `SIZE_10`, `SIZE_6X9`, `SIZE_9X12`, `SIZE_9`, `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`, `FedExEnvelope`, `FedExPak`, `FedEx10kgBox`, `FedEx25kgBox`, `FedExSmallBox`, `FedExMediumBox`, `FedExLargeBox`, `FedExExtraLargeBox`, `CUSTOM_BOX` ) | Input / Output |
| `RetEnvIMbTypeID` | Enum (`NO_IMB`, `IMB_WITHOUT_RECIPIENT_ADDRESS`, `IMB_WITH_RECIPIENT_ADDRESS`, `IMB_WITH_RECIPIENT_ADDRESS_ON_ABOVE`) | Obsoleted |
| `RetEnvIMbImage` | base64Binary | Output |
| `RetEnvIMbNo` | string | Output |
| `PostageImage` | base64Binary | Output |
| `WeightOz` | decimal | Input / Output |
| `MessageCode` | int | Output |
| `LabelDate` | dateTime | Input / Output |
| `BarCodeNo` | string | Output |
| `LabelImage` | base64Binary | Output |
| `LabelImageInd` | boolean | Input / Output |
| `IMbEncoded` | string | Obsoleted |
| `RetEnvIMbEncoded` | string | Obsoleted |
| `SignatureConfirmationAmt` | decimal | Input / Output |
| `BatchID` | int | Input / Output |
| `BatchArticleCount` | short | Input / Output |
| `RetEnvTrackingNo` | string | Output |
| `RetEnvBarcodeNo` | string | Output |
| `RetEnvLabelImage` | base64Binary | Output |
| `RetEnvelopeTypeID` | Enum (`DEFAULT`, `SIZE_10`, `SIZE_6X9`, `SIZE_9X12`, `SIZE_9`, `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`, `FedExEnvelope`, `FedExPak`, `FedEx10kgBox`, `FedEx25kgBox`, `FedExSmallBox`, `FedExMediumBox`, `FedExLargeBox`, `FedExExtraLargeBox`) | Input / Output |
| `TotalPostageAmt` | decimal | Input / Output |
| `RecipientPhoneNo` | string | Input / Output |
| `ImageResolution` | Enum (`Default`, `High`, `Medium`, `Low`) | Input |
| `OutputFileFormat` | Enum (`PNG`, `JPG`, `TIFF`, `PDF`, `ZPL`) | Input |
| `LayoutCode` | int | Input |
