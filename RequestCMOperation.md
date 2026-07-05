# RequestCMOperation Web Method Reference

This document outlines the fields for `mReq` and `CMLoadItem` objects used in the `RequestCMOperation` web method. Both objects are present in the SOAP Request and Response envelopes, so their schema direction is fundamentally **Input / Output** (though some fields may functionally serve strictly as outputs, such as error messages and base64 generated images).

## Understanding "Default" Enum Values

Several fields within the `mReq` and `CMLoadItem` objects utilize enumerations that include a `Default` (or `DEFAULT`) option.

Passing `Default` acts as a **passthrough command** to the server. It instructs the API to ignore the payload value for that specific field and instead fallback to the pre-configured account or system-level settings associated with your `LicenseID` or `ClientID`.

**The Fallback Logic:**

1. **If `Default` is passed (or the field is omitted):** The server processes the request using your established account preferences.
2. **If a specific Enum is passed (e.g., `High`, `PDF`, `SIZE_10`):** The server overrides your account preferences for this specific transaction and strictly enforces the requested value.

### Examples in Practice:

* **`MethodPaymentType`:**
  * If set to `Default`, the server will charge the postage to the primary payment method configured on your account.
  * If set to `PCPostage`, it will explicitly force the transaction through the PC Postage gateway, overriding your standard account settings.


* **`EnvelopeTypeID`:** 
  * Passing `DEFAULT` allows the server to automatically calculate the best envelope size based on routing rules.
  * Passing `SIZE_6X9` forces the rendering engine to strict 6x9 dimensions regardless of the template's standard behavior.


### Rules and Important Tips
![Mailobjects Request Label Decision Tree](https://github.com/user-attachments/assets/4f120e3f-489b-445c-8241-9c570e40b3ff)


<details>
<summary><b>mReq</b> Fields</summary>

| Name Field | Type | Direction |
| --- | --- | --- |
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

</details>


<details>
<summary><b>CMLoadItem</b> Fields</summary>

| Name Field | Type | Direction |
| --- | --- | --- |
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
| `RetEnvelopeTypeID` | Enum (`DEFAULT`, `SIZE_10`, `SIZE_6X9`, `SIZE_9X12`, `SIZE_9`, `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`, `FedExEnvelope`, `FedExPak`, `FedEx10kgBox`, `FedEx25kgBox`, `FedExSmallBox`, `FedExMediumBox`, `FedExLargeBox`, `FedExExtraLargeBox`, `CUSTOM_BOX`) | Input / Output |
| `TotalPostageAmt` | decimal | Input / Output |
| `RecipientPhoneNo` | string | Input / Output |
| `ImageResolution` | Enum (`Default`, `High`, `Medium`, `Low`) | Input / Output|
| `OutputFileFormat` | Enum (`PNG`, `JPG`, `TIFF`, `PDF`, `ZPL`) | Input |
| `OutboundLabelLayoutCode` | int | Input / Output|
| `ReturnLabelLayoutCode` | int | Input / Output|

</details>

### USPS Layout Codes (`OutboundLabelLayoutCode` / `ReturnLabelLayoutCode`)

### Understanding Default Layout Behavior (`Code = 0`)

The `OutboundLabelLayoutCode` and `ReturnLabelLayoutCode` fields are integers used to explicitly dictate the visual formatting and dimensions of the generated labels or documents.

However, if these fields are omitted from your request, or explicitly passed as `0` (Not Determined), the API is designed to automatically resolve the best layout for you:

**The Fallback Logic:**
If `OutboundLabelLayoutCode = 0` (or `ReturnLabelLayoutCode = 0`), the server evaluates the `TemplateID` or `EnvelopeTypeID` provided in the request and automatically applies the **Version 1 (V1)** standard layout for that specific media type.

**Examples in Practice:**

* **Scenario A:** You are generating a Priority Mail label but pass `OutboundLabelLayoutCode = 0`. The system will automatically select `10210101` (`Defined_USPS_Label_Package_V1`), returning the standard 4x6 package label.
* **Scenario B:** You are generating a First-Class Mail letter but pass `OutboundLabelLayoutCode = 0`. The system will automatically select `10210001` (`Defined_USPS_Label_Envelope_V1`), returning the standard compact window envelope layout.

| LayoutCode Number | Name and Sample | Matched By | Description |
| --- | --- | --- | --- |
| **10100101** | <details><summary>`Defined_HeadLogix_Mailobjects_PresortingChecklistReport_V1`</summary><br><kbd><img src="https://github.com/user-attachments/assets/00aca6ad-6a8f-4445-99da-e89ab1cf0cb0"></kbd></details> | N/A | HeadLogix: Mailobjects Presorting Checklist Report Version 1 on Portrait Letter Page. |
| **10200101** | <details><summary>`Defined_USPS_Component_IMpb_BarcodeOnly`</summary><br><kbd><img src="https://github.com/user-attachments/assets/8ba033fd-5a6b-4487-b332-85d8f9943033"></kbd></details> | N/A | USPS Standalone IMpb Component. Version 1: Barcode Only. |
| **10200102** | <details><summary>`Defined_USPS_Component_IMpb_BarcodeAndTrackingNumberOnly`</summary><br><kbd><img src="https://github.com/user-attachments/assets/496f25aa-e903-455a-80c8-4b211544af9c"></kbd></details> | N/A | USPS Standalone IMpb Component. Version 2: Barcode and TrackingNumber Only. |
| **10200103** | <details><summary>`Defined_USPS_Component_IMpb_Full`</summary><br><kbd><img src="https://github.com/user-attachments/assets/12f47dae-a798-415c-bb65-ee176ab0722c"></kbd></details> | N/A | USPS Standalone IMpb Component. Version 3: Barcode with Horizontal Identification Bars, Banner, and Tracking Digits. |
| **10200201** | <details><summary>`Defined_USPS_Component_IMb_BarcodeOnly`</summary><br><kbd><img src="https://github.com/user-attachments/assets/b0d12c14-d1de-4646-a380-63c334fa9fee"></kbd></details> | N/A | USPS Standalone IMb Component. Version 1: Barcode Only. |
| **10210001** | `Defined_USPS_Label_Envelope_V1` <br><details><summary>Regular First-Class Envelope (Letter or Flat) Sample</summary><kbd><img src="https://github.com/user-attachments/assets/b7963780-5f6d-4004-afe6-fc91059a6e00"></kbd></details><details><summary>Certified First-Class Envelope (Letter or Flat) Sample</summary><kbd><img src="https://github.com/user-attachments/assets/2810311e-4124-4db1-bd66-1a507c365b26"></kbd></details> | `ShipTypeID` is `7` or `2` and `EnvelopeTypeID` is `SIZE_10` | USPS First-Class Mail (Compact Edition). Window Size: 6.5"(W) x 2.42"(H). |
| **10210002** | `Defined_USPS_Label_Envelope_V2` <br><details><summary>Regular First-Class Envelope (Letter or Flat) Sample</summary><kbd><img src="https://github.com/user-attachments/assets/d713eb49-b4a4-448a-b8f5-88503f7231f7"></kbd></details><details><summary>Certified First-Class Envelope (Letter or Flat) Sample</summary><kbd><img src="https://github.com/user-attachments/assets/f706068d-cd99-4770-9d5a-9cc0f5430785"></kbd></details> | `ShipTypeID` is `7` or `2` and `EnvelopeTypeID` is `SIZE_10` | USPS First-Class Mail (Compact Edition). Window Size: 6.5"(W) x 2.42"(H). Formatted on Tri-Folded Letter for Envelope Size #10 (4.125" x 9.5"). |
| **10210003** | `Defined_USPS_Label_Envelope_V3` <br><details><summary>Regular First-Class Envelope (Letter or Flat) Sample</summary><kbd><img src="https://github.com/user-attachments/assets/43314fdf-38dd-4b1e-9547-50c2b2cf1eb5"></kbd></details><details><summary>Certified First-Class Envelope (Letter or Flat) Sample</summary><kbd><img src="https://github.com/user-attachments/assets/9defacf4-10d6-4161-9145-d471dce82a54"></kbd></details> | `ShipTypeID` is `7` or `2` and `EnvelopeTypeID` is not `SIZE_10` | USPS First-Class Mail. Window Size: 6.5"(W) x 3.25"(H). |
| **10210004** | `Defined_USPS_Label_Envelope_V4` <br><details><summary>Regular First-Class Envelope (Letter or Flat) Sample</summary><kbd><img src="https://github.com/user-attachments/assets/3d36570b-1fec-440c-a97f-e8d52ae973f5"></kbd></details><details><summary>Certified First-Class Envelope (Letter or Flat) Sample</summary><kbd><img src="https://github.com/user-attachments/assets/3a1919b4-c799-4d0e-8eba-396fa23a291e"></kbd></details> | `ShipTypeID` is `7` or `2` and `EnvelopeTypeID` is not `SIZE_10` | USPS First-Class Mail. Window Size: 6.5"(W) x 3.25"(H). Formatted on Letter for Catalog #10 1/2 (9.0" x 12.0") or Bi-Folded Letter for Booklet #6 5/8 (6.0" x 9.5"). |
| **10210101** | <details><summary>`Defined_USPS_Label_Package_V1`</summary><br><kbd><img src="https://github.com/user-attachments/assets/cc8c53c1-b32d-4d35-9ed2-96ce8bbae16e"></kbd></details> | `ShipTypeID` is `1`, `12`, `13` or `RetEnvTypeID` = 3 (USPS Return Label) | USPS Priority Mail Label (includes Parcel, Return Priority). Size 4"(W) x 6"(H). |
| **10210102** | <details><summary>`Defined_USPS_Label_Package_V2`</summary><br><kbd><img src="https://github.com/user-attachments/assets/d1fa013f-9c2e-4b81-8ec7-a9df1a702f3a"></kbd></details> | `ShipTypeID` is `1`, `12`, `13` or `RetEnvTypeID` = 3 (USPS Return Label) | USPS Priority Mail Label. Size 4"(W) x 6"(H). Formatted on Landscape Letter (Left Side). |
| **10210103** | <details><summary>`Defined_USPS_Label_Package_V3`</summary><br><kbd><img src="https://github.com/user-attachments/assets/e5f97ada-6afb-46b4-9e34-ef9953d621af"></kbd></details> | `ShipTypeID` is `1`, `12`, `13` or `RetEnvTypeID` = 3 (USPS Return Label) | USPS Priority Mail Label. Size 4"(W) x 6"(H). Formatted on Landscape Letter (Right Side). |
| **10210201** | <details><summary>`Defined_USPS_Label_BRM_V1`</summary><br><kbd><img src="https://github.com/user-attachments/assets/5b35dea4-cb4e-4942-8ddd-c7b44a8058f0"></kbd></details> | `RetEnvTypeID` = 2 (USPS BRM Envelope) | USPS Business Reply Mail (BRM). Size 3.5"(W) x 2"(H). |
| **10210202** | <details><summary>`Defined_USPS_Label_BRM_V2`</summary><br><kbd><img src="https://github.com/user-attachments/assets/bcc388f2-c296-4206-98c4-f69b0de86225"></kbd></details> | `RetEnvTypeID` = 2 (USPS BRM Envelope) | USPS Business Reply Mail (BRM). Size 3.5"(W) x 2"(H). Formatted on Tri-Folded Letter for Commercial Envelope #9 (3.875" x 8.875"). |
| **10210203** | <details><summary>`Defined_USPS_Label_BRM_V3`</summary><br><kbd><img src="https://github.com/user-attachments/assets/c714169a-cf54-4df4-93d0-1add10901a3e"></kbd></details> | `RetEnvTypeID` = 2 (USPS BRM Envelope) | USPS Business Reply Mail (BRM). Size 3.5"(W) x 2"(H). Formatted on Landscape Letter for Catalog #10 1/2 (9.0" x 12.0"). |
| **10210301** | <details><summary>`Defined_USPS_Label_Tray_V1`</summary><br><kbd><img src="https://github.com/user-attachments/assets/0f132239-8647-46cf-ad86-ab76f395874d"></kbd></details> | N/A | USPS Standard Commercial Tray Label. Size 3.5"(W) x 2"(H). |
| **10210401** | <details><summary>`Defined_USPS_Label_Container_V1`</summary><br><kbd><img src="https://github.com/user-attachments/assets/f549d942-8f2b-4637-80f2-043029646691"></kbd></details> | N/A | USPS Standard Container / Sack Label. Size 11"(W) x 8"(H). Formatted on Landscape Letter. |
| **10210402** | <details><summary>`Defined_USPS_Label_Container_V2`</summary><br><kbd><img src="https://github.com/user-attachments/assets/82bee53e-ce0e-48c6-a24d-7cbeba7c5dea"></kbd></details> | N/A | USPS Standard Container / Sack Label. Size 6"(W) x 4"(H). including 2D Matrix Barcode.  |
| **10220001** | `Defined_USPS_Form_PS5630_V1` | N/A | USPS SCAN Form (PS Form 5630). |
| **10220101** | `Defined_USPS_Form_PS3665_V1` | N/A | USPS Certificate of Mailing (PS Form 3665). |
| **10220201** | `Defined_USPS_Form_PS3877_V1` | N/A | USPS Firm Mailing Book for Accountable Mail (PS Form 3877). |


<img width="1055" height="1491" alt="image" src="https://github.com/user-attachments/assets/db78e551-d006-4e2e-b969-6b0308998ae4" />


<details>
<summary>How to Create Different Mailings</summary>

## `No Extra Service` (Plain or Regular)
> - **`ShipTypeID`**:
>   * for Priority: `1`
>   * for First-Class (Letter or Flat): `2`
>   * for USPS Ground Advantage: `13`
> - **`EnvelopeTypeID`**: 
>   * for First-Class Letter: `SIZE_10`, `SIZE_6X9`
>   * for First-Class Flat:  `SIZE_6X9`, `SIZE_9X12`
>   * for Priority Flat Rates: `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`
>   * for Priority Variable Zone Rate: `CUSTOM_BOX`
>   * for USPS Ground Advantage: `CUSTOM_BOX`
> - **`NoERRInd`**: `True`
> - **`RestrictedInd`**: `False`

## Including `Certified` Extra Services
> - **`ShipTypeID`**:
>   * for Priority: `12`
>   * for First-Class (Letter or Flat): `7`
> - **`EnvelopeTypeID`**: 
>   * for First-Class Letter: `SIZE_10`, `SIZE_6X9`
>   * for First-Class Flat:  `SIZE_6X9`, `SIZE_9X12`
>   * for Priority Flat Rates: `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`
>   * for Priority Variable Zone Rate: `CUSTOM_BOX`
> - **`NoERRInd`**: `True`
> - **`RestrictedInd`**: `False`

## Including `Certified` + `Electronic Return Receipt` Extra Services
> - **`ShipTypeID`**:
>   * for Priority: `12`
>   * for First-Class (Letter or Flat): `7`
> - **`EnvelopeTypeID`**: 
>   * for First-Class Letter: `SIZE_10`, `SIZE_6X9`
>   * for First-Class Flat:  `SIZE_6X9`, `SIZE_9X12`
>   * for Priority Flat Rates: `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`
>   * for Priority Variable Zone Rate: `CUSTOM_BOX`
> - **`NoERRInd`**: `False`
> - **`RestrictedInd`**: `False`

## Including `Certified` + `Restricted Delivery Requested` Services
> - **`ShipTypeID`**:
>   * for Priority: `12`
>   * for First-Class (Letter or Flat): `7`
> - **`EnvelopeTypeID`**: 
>   * for First-Class Letter: `SIZE_10`, `SIZE_6X9`
>   * for First-Class Flat:  `SIZE_6X9`, `SIZE_9X12`
>   * for Priority Flat Rates: `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`
>   * for Priority Variable Zone Rate: `CUSTOM_BOX`
> - **`NoERRInd`**: `True`
> - **`RestrictedInd`**: `True`

## Including `Certified` + `Restricted Delivery Requested` + `Electronic Return Receipt` Services
> - **`ShipTypeID`**:
>   * for Priority: `12`
>   * for First-Class (Letter or Flat): `7`
> - **`EnvelopeTypeID`**: 
>   * for First-Class Letter: `SIZE_10`, `SIZE_6X9`
>   * for First-Class Flat:  `SIZE_6X9`, `SIZE_9X12`
>   * for Priority Flat Rates: `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`
>   * for Priority Variable Zone Rate: `CUSTOM_BOX`
> - **`NoERRInd`**: `False`
> - **`RestrictedInd`**: `True`

## Including `Signature Confirmation` Services
> - **`ShipTypeID`**:
>   * for Priority: `1`
>   * for USPS Ground Advantage: `13`
> - **`EnvelopeTypeID`**: 
>   * for Priority Flat Rates: `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`
>   * for Priority Variable Zone Rate: `CUSTOM_BOX`
>   * for USPS Ground Advantage: `CUSTOM_BOX`
> - **`NoERRInd`**: `False`
> - **`RestrictedInd`**: `False`

## Including `Signature Confirmation` + `Restricted Delivery Requested` Services
> - **`ShipTypeID`**:
>   * for Priority: `1`
>   * for USPS Ground Advantage: `13`
> - **`EnvelopeTypeID`**: 
>   * for Priority Flat Rates: `SIZE_PRIORITY_FLAT`, `SIZE_PRIORITY_MEDIUM_BOX`, `SIZE_PRIORITY_LARGE_BOX`
>   * for Priority Variable Zone Rate: `CUSTOM_BOX`
>   * for USPS Ground Advantage: `CUSTOM_BOX`
> - **`NoERRInd`**: `False`
> - **`RestrictedInd`**: `True`

## USPS Tracking Number
> * Tracking numbers starting with `92` or `93` indicate an AI code, meaning the mailing payment type is Commercial (Permit or Metered).
> * Tracking numbers starting with `94` are currently assigned to Online Certified Mail vendors.
> * The 3 digits following the AI code are called the STC code, which identifies the mail class and extra services.

The tracking number structure for Permit and Metered mailings according to the following STC mappings:

* Plain First-Class Letter & Flat: `000`
* Plain Priority Mail: `055`
* Certified First-Class Letter & Flat: `071`
* Certified First-Class Letter & Flat + Electronic Return Receipt: `148`
* Certified First-Class Letter & Flat + Restricted Delivery: `149`
* Certified First-Class Letter & Flat + Electronic Return Receipt + Restricted Delivery: `360`
* Certified Priority Mail: `026`
* Certified Priority Mail + Electronic Return Receipt: `028`
* Certified Priority Mail + Restricted Delivery: `032`
* Certified Priority Mail + Electronic Return Receipt + Restricted Delivery: `081`
* Priority Mail + Signature Confirmation: `055`
* Priority Mail + Signature Confirmation + Electronic Return Receipt: `108`
* Priority Mail + Signature Confirmation + Restricted Delivery: `983`

</details>