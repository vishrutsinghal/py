# ThreadCount Inventory — OCR Agent Handoff

## Objective

Finish the clothing-inventory Android app so a user can photograph a garment tag and have the app populate product details with minimal manual entry.

The target fields are:

- barcode / SKU
- brand
- product name or product type
- category
- size
- colour
- quantity
- MRP
- sale price (when printed; otherwise user-entered)
- scanned-by user
- record date and time

The app must retain date-wise inventory history and export it to Excel.

## Current implementation

### App location

`/Users/vsingha7/Desktop/cloudhop/clothing-inventory`

### Android project

`clothing-inventory/android-native`

### Current deployed package

| Item | Value |
|---|---|
| Package ID | `com.threadcount.inventory` |
| Connected test device | `RFCT21B1DKP` |
| Current APK | `android-native/app/build/outputs/apk/debug/app-debug.apk` |
| Build target | Android API 36 |
| Minimum Android version | API 23 |

### Working features

- Camera barcode scanning through the Android WebView camera API.
- Manual barcode entry fallback.
- Clothing data form: barcode, brand, product name, category, size, colour, quantity, MRP, sale price, scanned-by, and date.
- Dynamic category suggestions. A category entered for one item becomes a suggestion for later items.
- Local product lookup: a prior matching barcode pre-fills saved details.
- Date-wise inventory history with full columns, daily MRP total, daily sale-value total, and date selection.
- Excel `.xlsx` export with one worksheet per record date.
- Records are stored in browser local storage on the phone. They survive a normal `adb install -r` app update but do not survive app-data clearing or uninstall.

### Important files

| File | Purpose |
|---|---|
| `index.html` | Form and inventory-history UI |
| `app.js` | Local data store, barcode workflow, Excel writer, history rendering |
| `styles.css` | Responsive mobile styling |
| `android-native/app/src/main/java/com/threadcount/inventory/MainActivity.java` | Secure local HTTPS WebView host and camera permission handling |
| `android-native/app/build.gradle` | Android app build and web-asset sync task |
| `android-native/settings.gradle` | Maven repositories, ordered Maven Central then Google |

## Confirmed blockers

### 1. Current scanner does not read tag text

The app currently scans barcodes only. Barcode data cannot reliably provide MRP, colour, size, or product type unless a matching item already exists in the local product catalog.

For example, this tag contains structured values that barcode scanning alone cannot retrieve:

| Tag label | Intended field |
|---|---|
| `MRP (Incl. of all taxes) ₹799.00` | MRP = `799.00` |
| `SIZE: W 76 cm X L 2.05 m` and `FS` | Size = `FS`; dimensions = `W 76 cm × L 2.05 m` |
| `NAVY BLUE` | Colour = `Navy Blue` |
| `WOMEN STOLES` | Product type = `Women Stoles` |
| `ART: 443905067001` | SKU/article = `443905067001` |
| `NET QTY: 1 Number` | Quantity = `1` |

### 2. On-device OCR library is blocked by corporate TLS trust

The recommended implementation is Google ML Kit Text Recognition on-device. Official dependencies include:

```gradle
implementation 'com.google.mlkit:text-recognition:16.0.1'
```

or the smaller Google Play services version:

```gradle
implementation 'com.google.android.gms:play-services-mlkit-text-recognition:19.0.2'
```

The current machine cannot download from Google Maven because Java reports:

```text
PKIX path building failed:
SunCertPathBuilderException: unable to find valid certification path
```

This is a corporate TLS/interception certificate trust issue. The artifact is not available from Maven Central (HTTP 404 verified), so reordering repositories cannot provide OCR.

Do not weaken TLS validation or use an insecure Gradle setting to bypass this issue.

### 3. Native Google Code Scanner dependency has the same repository issue

`com.google.android.gms:play-services-code-scanner:16.1.0` could not be added for the same Google Maven trust reason. The current build intentionally uses WebView camera scanning instead.

## Required prerequisite for OCR

Obtain one of the following from the organization before adding the OCR dependency:

1. The organization’s approved Maven mirror containing Google Maven artifacts; or
2. The corporate root/intermediate CA imported into the JDK trust store used by Gradle/Android Studio; or
3. An approved Android/Gradle dependency proxy that can retrieve Google Maven artifacts.

Validate the prerequisite with:

```bash
JAVA_HOME='/Applications/Android Studio.app/Contents/jbr/Contents/Home' \
ANDROID_HOME=/Users/vsingha7/Library/Android/sdk \
/Users/vsingha7/.gradle/wrapper/dists/gradle-9.9.3-bin/190gi9k6l4f1fob4sut7oct5/gradle-9.9.3/bin/gradle \
--no-daemon assembleDebug
```

## Recommended design

### Privacy-first architecture

Use **on-device OCR**. Do not send tag images to a cloud AI service by default. A cloud model may be considered later only with explicit approval, defined retention, and a managed credential path.

```text
Take tag photo
      |
      v
On-device OCR (ML Kit)
      |
      v
Normalize text + deterministic label parser
      |
      +--> High-confidence values: populate form automatically
      |
      +--> Low-confidence/absent values: highlight only those fields for review
      |
      v
User saves item
      |
      v
Local product catalog learns barcode/SKU -> confirmed values
```

### Tag-capture user experience

1. User taps **Read tag**.
2. App opens a tag-photo capture screen with guidance: hold tag flat, include only the tag, ensure readable lighting.
3. OCR runs locally after capture.
4. Show a concise review state, for example:

```text
Detected: Women Stoles · Navy Blue · FS · MRP ₹799
Needs confirmation: category
```

5. Pre-fill fields and mark only uncertain fields for user review.
6. When saved, persist the corrected values under both barcode and article/SKU where available.

### OCR output contract

Keep OCR raw text separate from normalized fields.

```json
{
  "raw_text": "MRP (Incl. of all taxes) ₹799.00 ...",
  "fields": {
    "mrp": {"value": 799.0, "confidence": "high", "source": "MRP label"},
    "size": {"value": "FS", "confidence": "high", "source": "size line"},
    "colour": {"value": "Navy Blue", "confidence": "high", "source": "colour line"},
    "product_type": {"value": "Women Stoles", "confidence": "high", "source": "product line"},
    "category": {"value": "Stole", "confidence": "medium", "source": "type mapping"}
  },
  "unresolved": ["salePrice"]
}
```

Never invent a value. A missing or uncertain tag value must remain unset and be surfaced for confirmation.

### Deterministic parsing rules

Start with label-driven extraction; do not rely only on free-form AI inference.

| Field | Primary patterns |
|---|---|
| MRP | `MRP`, `MRP (Incl. of all taxes)`, `₹`, `Rs.` followed by amount |
| Sale price | `Sale Price`, `Offer Price`, `Selling Price` followed by amount |
| Size | `SIZE`, `FS`, `Free Size`, standard garment sizes (`XS`–`XXXL`), dimensional values |
| Colour | `COLOUR`, `COLOR`, or uppercase colour line near size/product fields |
| Product type | `PRODUCT`, `TYPE`, or a product line such as `WOMEN STOLES` |
| SKU | `ART`, `ARTICLE`, `STYLE`, `SKU`, `ITEM CODE` |
| Quantity | `NET QTY`, `QTY`, `PCS`, `NUMBER` |
| Barcode | Barcode result first; OCR fallback only if a valid checkable EAN/UPC is found |

Create a maintained, local type-to-category mapping. Example:

```text
WOMEN STOLES -> category: Accessories, productType: Women Stoles
KURTA -> category: Ethnic Wear, productType: Kurta
T-SHIRT -> category: Tops, productType: T-Shirt
```

When no mapping exists, add the detected product type as a category suggestion only after the user confirms it.

## Data model changes

Extend each local inventory record with optional extraction metadata:

```js
{
  // Existing fields...
  tagRawText: "...",
  tagImageCapturedAt: "2026-12-11T...Z",
  articleNumber: "443905067001",
  dimensions: "W 76 cm × L 2.05 m",
  extractedFields: {
    mrp: { confidence: "high", source: "MRP label" },
    category: { confidence: "medium", source: "type mapping" }
  }
}
```

Avoid storing full tag images in local storage by default; images are large and can exhaust WebView storage. Store them only if users explicitly need audit images, preferably in an approved backend with defined retention.

## Build notes

### Current Android build toolchain

- Android Gradle Plugin: `9.4.1` (cached locally)
- Gradle binary: `9.9.3` cached in `/Users/vsingha7/.gradle/wrapper/dists/...`
- JDK: `/Applications/Android Studio.app/Contents/jbr/Contents/Home`
- SDK: `/Users/vsingha7/Library/Android/sdk`

### Why AGP changed

The original AGP `8.8.2` could not resolve. `9.4.1` was cached locally. The Gradle asset source set was updated to use a concrete directory because Gradle 9 rejects a `Provider` instance in Android source sets.

### Build and install

```bash
cd /Users/vsingha7/Desktop/cloudhop/clothing-inventory/android-native
JAVA_HOME='/Applications/Android Studio.app/Contents/jbr/Contents/Home' \
ANDROID_HOME=/Users/vsingha7/Library/Android/sdk \
/Users/vsingha7/.gradle/wrapper/dists/gradle-9.9.3-bin/190gi9k6l4f1fob4sut7oct5/gradle-9.9.3/bin/gradle \
--no-daemon assembleDebug

/Users/vsingha7/Library/Android/sdk/platform-tools/adb -s RFCT21B1DKP install -r \
app/build/outputs/apk/debug/app-debug.apk
```

## Acceptance criteria

1. User can scan a barcode or tap **Read tag**.
2. A clear tag like the example produces MRP, size, colour, product type, quantity, and article number without manual typing.
3. Category is inferred only from an approved local mapping or explicitly selected/confirmed by the user.
4. Every auto-filled field shows enough context for the user to correct it.
5. Corrected data is remembered for future barcode/SKU scans.
6. Each saved record remains visible in date-wise history and Excel export.
7. OCR works with no network after the app/model is installed.
8. Build uses approved dependency sources and does not bypass TLS validation.
