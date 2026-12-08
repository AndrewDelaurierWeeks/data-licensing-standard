# The Data Licensing Standard for AI

Requirements, evidence and scoring for AI training data vendors. Version 0.1 (v0.1), public draft for adoption, 2026-11-24. Andrew Delaurier Weeks.

Licensed datasets, human data, synthetic data, sensor records, evaluation data and RL environments, and the brokers, marketplaces and vendors that supply them.

The edition is dated 2026-11-24, the UTC date of its seal. It supersedes the edition sealed on 2026-11-16, published under an earlier name and earlier file names, whose source has the SHA-256 `626b49613704368ae40b17d5cbbe20dfd3559961883d25cb8a1e9366dd21bf86`; that edition is archived at https://github.com/AndrewDelaurierWeeks/data-licensing-standard/commit/9ef537703d4ef6d2fe7114da85f2dd584f31ba78.

Written and published by the author in a personal capacity. No employer or client of the author took part in it, reviewed it, or is bound by it, and no employer of the author has any role in the practice described in Part 6. Reading it forms no engagement and no professional relationship. It is a procurement standard; it contains no legal advice and is no audit, certification or assurance of any result.

**Conflict disclosure.** The author expects to perform attestation work of the kind Requirement 4 describes through a practice of his own, described in Part 6, and states its rules there; he is also building other businesses in this market, whose work Part 6, rule 3 bars the practice from attesting. Requirement 4 is met by any independent party, including existing audit and assurance firms; no attester receives preference under this document, and the author's own practice is subject to Part 5 like any other. Those other businesses may supply evidence of kinds this document names, among them logs and receipts of the form R9's M line names. Evidence is scored on the tier line it meets, whoever supplied it, and no source of evidence receives preference under this document.

## The files

| File | What it is |
|---|---|
| `TDLS-AI-v0.1.pdf` | The document, 83 pages |
| `TDLS-AI-v0.1.md` | The Markdown source of the document's text |
| `TDLS-AI-v0.1.sha256` | The SHA-256 of the PDF and of the source text |
| `TDLS-AI-v0.1.tsr` | The RFC 3161 time-stamp token over the SHA-256 of the PDF |
| `TDLS-AI-v0.1.md.tsr` | The RFC 3161 time-stamp token over the SHA-256 of the source text |
| `schema/tdls-ai-vendor-declaration.schema.json` | The vendor declaration schema (JSON Schema 2020-12), version 0.3.0, `https://datalicensingstandard.org/schema/0.3.0/tdls-ai-vendor-declaration.schema.json` |
| `schema/example-declaration.json` | An example declaration |
| `schema/validate.py` | The validator, with the converter for a record in the form of OASIS Data Provenance Metadata Version 1.0, Committee Specification Draft 01 |
| `schema/crosswalk-0.3.0.json` | The crosswalk of Annex A, machine-readable |
| `schema/LICENSE` | The MIT License of the schema, the example, the validator and the crosswalk file |
| `.gitattributes` | Tells Git to keep line ends as stored, so a checkout holds the hashed bytes of the source text |

## Verify the seal

The two tokens were issued by DigiCert's time-stamp authority, signing certificate DigiCert SHA256 RSA4096 Timestamp Responder 2026 1, policy 2.16.840.1.114412.7.1, on 2026-11-24, at 19:19:59 UTC for the PDF and at 19:21:04 UTC for the source text.

Check both files against `TDLS-AI-v0.1.sha256`:

```
sha256sum -c TDLS-AI-v0.1.sha256
```

It prints `TDLS-AI-v0.1.pdf: OK` and `TDLS-AI-v0.1.md: OK`.

Verify each token against its file. The root certificate is the self-signed DigiCert Trusted Root G4, SHA-256 fingerprint `55:2F:7B:DC:F1:A7:AF:9E:6C:E6:72:01:7F:4F:12:AB:F7:72:40:C7:8E:76:1A:C2:03:D1:D9:D2:0A:C8:99:88`. DigiCert lists this fingerprint and offers a PEM file of the root on its page DigiCert Trusted Root Authority Certificates, https://knowledge.digicert.com/general-information/digicert-trusted-root-authority-certificates (read 2026-11-17). On Debian and Ubuntu the system store holds it at the path shown:

```
openssl ts -verify -data TDLS-AI-v0.1.pdf -in TDLS-AI-v0.1.tsr -CAfile /etc/ssl/certs/DigiCert_Trusted_Root_G4.pem
openssl ts -verify -data TDLS-AI-v0.1.md -in TDLS-AI-v0.1.md.tsr -CAfile /etc/ssl/certs/DigiCert_Trusted_Root_G4.pem
```

Each command prints `Verification: OK`, after a line on standard error that names OpenSSL's configuration file.

On another system, use a PEM file of this root certificate in place of that path. This command, with the path of that file in place of FILE, prints the certificate's fingerprint:

```
openssl x509 -in FILE -noout -fingerprint -sha256
```

To read each token's time (the line `Time stamp:`):

```
openssl ts -reply -in TDLS-AI-v0.1.tsr -text
openssl ts -reply -in TDLS-AI-v0.1.md.tsr -text
```

That printout's `TSA` field reads `unspecified`; the authority is named in the signing certificate inside the token, and this command prints the token's certificates:

```
openssl ts -reply -in TDLS-AI-v0.1.tsr -token_out | openssl pkcs7 -inform DER -print_certs -noout
```

Among the certificates printed is one named DigiCert Trusted Root G4 and issued by DigiCert Assured ID Root CA. It is a cross-signed certificate for the same key, carried in the token; the verify commands trust the self-signed root with the fingerprint given above.

## Validate a declaration

```
cd schema
python3 -m venv .venv
.venv/bin/pip install jsonschema rfc3339-validator
.venv/bin/python validate.py tdls-ai-vendor-declaration.schema.json example-declaration.json
```

Debian 12 and Ubuntu 24.04 refuse `pip install` into the system Python (PEP 668), so these commands install into a virtual environment; on Debian and Ubuntu, `python3 -m venv` needs the python3-venv package. The commands were run with jsonschema 4.26.0 and rfc3339-validator 0.1.4 on Python 3.12 and 3.13. The last command prints `valid: example-declaration.json conforms to TDLS-AI Vendor Declaration (The Data Licensing Standard for AI, v0.1) (https://datalicensingstandard.org/schema/0.3.0/tdls-ai-vendor-declaration.schema.json)`. The validator exits 0 when the declaration conforms to the schema, 1 with every error listed when it does not, and 2 when it cannot run.

To turn a record in the form of OASIS Data Provenance Metadata Version 1.0, Committee Specification Draft 01 (07 May 2026), into a partial declaration, put the path of the record in place of RECORD.json; the release ships no sample record:

```
.venv/bin/python validate.py convert RECORD.json
```

It prints the partial declaration on standard output and, on standard error, one line for each field it converted, with that field's class in the crosswalk, carried or stricter, and a last line saying the result is partial and unsigned. The result is incomplete and unsigned, and it meets no tier of the standard until a named person at the vendor completes and signs it.

## The binding profile

`TDLS-AI-Binding-Profile-v1.0.md`, version 1.0, dated 2026-12-04, is a companion to the standard. It gives one form of words, the Specifications Pin, for referencing a vendor's signed declaration inside a license by hash, and it maps two published license forms to five clause roles. No publisher of a mapped form developed, reviewed, approved or endorsed it.

| File | What it is |
|---|---|
| `TDLS-AI-Binding-Profile-v1.0.md` | The binding profile |
| `TDLS-AI-Binding-Profile-v1.0.sha256` | The SHA-256 of the profile and of each `schema/` file named below |
| `TDLS-AI-Binding-Profile-v1.0.sha256.tsr` | The RFC 3161 time-stamp token over the SHA-256 of that list |
| `schema/validate.py` | The validator, version 0.3.1: the validation and conversion commands as published with v0.1, and two added commands, `bridge-croissant` and `read-license` |
| `schema/crosswalk-0.3.1.json` | Crosswalk 0.3.0 with the license-form rows of the profile |
| `schema/example-license-reading.json` | An example of the buyer's input file for `read-license`, for an invented license form |
| `schema/example-croissant.json` | An example dataset description for `bridge-croissant` |
| `schema/example-declaration-attested.json`, `schema/example-declaration-conflict.json`, `schema/example-declaration-fee.json`, `schema/example-declaration-gap.json` | Four example declarations for the cases the profile's section 6 describes |

The declaration schema stays at version 0.3.0. The files listed under "The files" are unchanged, except `schema/validate.py`, whose v0.1 text remains in this repository's history at commit `de671fb`.

### Verify the profile's seal

Check the files against the list:

```
sha256sum -c TDLS-AI-Binding-Profile-v1.0.sha256
```

It prints one line ending in `OK` for each file.

Verify the token against the list, with the root certificate named under "Verify the seal":

```
openssl ts -verify -data TDLS-AI-Binding-Profile-v1.0.sha256 -in TDLS-AI-Binding-Profile-v1.0.sha256.tsr -CAfile /etc/ssl/certs/DigiCert_Trusted_Root_G4.pem
```

It prints `Verification: OK`, after a line on standard error that names OpenSSL's configuration file.

To read the token's time (the line `Time stamp:`):

```
openssl ts -reply -in TDLS-AI-Binding-Profile-v1.0.sha256.tsr -text
```

### Read a license against a declaration

After the install commands under "Validate a declaration":

```
.venv/bin/python validate.py read-license example-license-reading.json --declaration example-declaration.json
```

It prints which blocks of the declaration are populated for each warranty in the buyer's file, each answer it marks with `[pin]`, and, where it marks none, the Specifications Pin with the declaration's SHA-256 filled in. Scoring is the buyer's. A buyer writes its own input file from the rows of `license_forms` in `schema/crosswalk-0.3.1.json`. The command exits 0 when every check it runs passes, 1 when any fails, and 2 when an input is of the wrong kind or the form check cannot run.

To request an RFC 3161 time-stamp token over a declaration, put the address of a time-stamp authority in place of URL:

```
openssl ts -query -data declaration.json -sha256 -cert -out declaration.tsq
curl -sS -H "Content-Type: application/timestamp-query" --data-binary @declaration.tsq URL -o declaration.tsr
```

Name the token file with `--tsr declaration.tsr`. The command then says whether the content type of a time-stamp token and the declaration's SHA-256 digest are present in the file; `openssl ts -verify` checks the token's structure and signature.

To turn a dataset description in the form of the MLCommons Croissant Format Specification, Version 1.1, into a partial declaration:

```
.venv/bin/python validate.py bridge-croissant example-croissant.json
```

It prints the partial declaration on standard output and, on standard error, each unwritten Annex A block, marked missing or partial. The result is partial and unsigned.

## The buyer gate

`schema/tdls-gate.py`, version 0.1.0, is a program a buyer runs before buying or ingesting data. It checks a vendor's declaration against the buyer's own files: the declaration's form under schema 0.3.0, the buyer's rules from a license reading file, the delivery's hash manifest, and the RFC 3161 time-stamp tokens over the declaration and over the manifest. It runs on the Python standard library, with nothing to install. It opens no network connection and starts no other program. It needs Python 3.11 or later, and was tested with Python 3.11, 3.12 and 3.13.

| File | What it is |
|---|---|
| `TDLS-AI-Gate-0.1.0.sha256` | The SHA-256 of `schema/tdls-gate.py` and of each file in `schema/gate-vectors/` |
| `TDLS-AI-Gate-0.1.0.sha256.tsr` | The RFC 3161 time-stamp token over the SHA-256 of that list |
| `schema/tdls-gate.py` | The buyer gate, version 0.1.0 |
| `schema/gate-vectors/` | The test cases: tokens, root certificates, declarations, license reading files and a hash manifest, with `vectors.json`, which lists each case and the answer expected |

### Verify the gate's seal

Check the files against the list:

```
sha256sum -c TDLS-AI-Gate-0.1.0.sha256
```

It prints one line ending in `OK` for each file.

Verify the token against the list, with the root certificate named under "Verify the seal":

```
openssl ts -verify -data TDLS-AI-Gate-0.1.0.sha256 -in TDLS-AI-Gate-0.1.0.sha256.tsr -CAfile /etc/ssl/certs/DigiCert_Trusted_Root_G4.pem
```

It prints `Verification: OK`, after a line on standard error that names OpenSSL's configuration file.

To read the token's time (the line `Time stamp:`):

```
openssl ts -reply -in TDLS-AI-Gate-0.1.0.sha256.tsr -text
```

### Check a declaration

In `schema/`:

```
python3 tdls-gate.py check --declaration example-declaration.json --reading example-license-reading.json
```

It prints a line with its version and the schema's, then one line for each check it runs, beginning `passes` or `fails`, with the places where the declaration does not meet the schema listed under that check. Then it prints any notices, the count of checks run and failed, and the SHA-256 of the license reading file and of the declaration. The command exits 0 when every check it runs passes, 1 when any fails, and 2 when an input is of the wrong kind or a check cannot run.

The flags:

- `--declaration FILE`, the vendor's declaration. Required.
- `--reading FILE`, the buyer's license reading file, in the form `read-license` reads. Its `pin` object may also carry `declaration_tsr_sha256`, the SHA-256 of the token over the declaration; `read-license` 0.3.1 reads the same file and passes over that key.
- `--declaration-tsr FILE`, the RFC 3161 time-stamp token over the declaration.
- `--manifest FILE`, the delivery's hash manifest, hashed with the algorithm the declaration names in `delivery.hash_algorithm`.
- `--manifest-tsr FILE`, the RFC 3161 time-stamp token over the manifest hash (R1).
- `--root FILE`, up to 16 root certificates in PEM, the form `openssl ts -verify -CAfile` reads. With it, the gate also checks each token's signature, its signing-certificate attribute, and a path of certificates from the token's signer to a root in this file. Without it, the gate checks that a token is granted and compares its imprint, and it checks nothing about who issued the token; those checks are left for `openssl ts -verify`.
- `--as-of DATE`, a date such as 2026-12-08. Where the declaration's `expires_at` has passed by that date, the gate prints a notice. The schema says of that date that it "sets no end to the vendor's statement about the delivery this declaration accompanies", so the notice changes no count and no exit code. The gate reads no clock.
- `--schema FILE`, the schema file. The gate runs only when the file's SHA-256 is that of schema 0.3.0 as published here.

The gate prints no mark on a vendor or a dataset.

With `--root`, these are the checks of a token and the clauses they rest on:

- The response and the token, read by their templates: RFC 3161, section 2.4.2; RFC 5652, sections 5.1 to 5.3.
- The content-type and message-digest attributes and the signature: RFC 5652, sections 5.4, 5.6, 11.1 and 11.2; RFC 8017, section 8.2.2; RFC 6090, sections 5.4.3 and 7.2.
- The signing-certificate attribute, which names the signer's certificate first: RFC 2634 and RFC 5035, section 5.4; RFC 5816.
- The path to a root, each certificate valid at the token's time, each issuer allowed to sign certificates within its path length: RFC 5280, sections 4.2.1.3, 4.2.1.9 and 6.1.
- The signer's certificate names time-stamping as its one purpose, in an extension marked critical: RFC 3161, section 2.3.

### Serve the gate to an agent

```
python3 tdls-gate.py serve --dir FOLDER
```

It runs a Model Context Protocol server over stdio, for protocol versions 2026-07-28 and 2025-11-25. The server offers one tool, `check_declaration`, which runs the checks of `check` on files inside FOLDER, named by paths relative to it. It opens each folder on the way to a file without following a link. On a system whose `os.open` takes no folder handle, it compares each file's real path with the folder's before it opens the file, and a link changed between the two is not caught. It reads only regular files of a fixed size or less, and no file with more than one hard link. Its answers hold no free text from a vendor's file: a value from that file appears in an answer only where the schema lists the values it may take, such as a tier or a hash algorithm.

### Run the test cases

In `schema/`:

```
python3 tdls-gate.py selftest
```

It prints `selftest: 238 cases run; failed: 0` and exits 0. For each token case, `vectors.json` also records the answer of `openssl ts -verify` (OpenSSL 3.0.13), run at the token's own time when the cases were made. No token case is accepted by the gate and refused by OpenSSL.

### Limits

- The gate checks no certificate for revocation.
- It reads signatures in RSASSA-PKCS1-v1_5 (RFC 8017) and in ECDSA on the curves P-256 and P-384, each with SHA-256, SHA-384 or SHA-512. Each of these gives exit 2:
  - another algorithm, or a signature algorithm whose hash differs from the signer's digest;
  - an RSA key with a modulus that is even, under 2048 or over 16384 bits, a public exponent that is even, under 65537 or over 64 bits, or an exponent not under the modulus;
  - a critical extension it does not read, or a key identifier marked critical;
  - name constraints, policy constraints, policy mappings, an inhibit any policy extension, IP address or autonomous system extensions, a proxy certificate extension or a certificate type extension (2.16.840.1.113730.1.1);
  - a token dated before 1970, extensions in a token, a revocation list carried in a token, more than 32 certificates in a token, two certificates in a token with the signer's serial number, a signer named by its key identifier, or a millisecond or microsecond count outside 1 to 999;
  - a policy qualifier other than a CPS pointer or a user notice, or one that does not fit its template in RFC 5280, section 4.2.1.4;
  - a certificate on the path, or a root, whose name differs only in case, spaces or string type from the name it must match;
  - two roots in the root file that fit one certificate;
  - a root file with any PEM block other than a certificate, or with an empty line inside a block, or a root that is not self-signed or whose own signature algorithm is not one the gate reads.
- It reads each token, and each certificate the token carries, in DER, and it compares names byte for byte, so a name in the TSA field, the signer's identifier or the signing-certificate attribute that differs only in case, spaces or string type fails its check. It requires the content-type attribute of RFC 5652, section 11.1, to name the content of a time-stamp token. It builds one path as `openssl ts -verify` in OpenSSL 3.0.13 does when run at the token's time: at each step a root that fits, or else, of the certificates the token carries whose name and key identifiers fit, the first valid at the token's time or else the one valid longest, and it refuses the token when that certificate's key does not verify. A self-signed certificate ends the path only where it is itself in the root file. It counts a certificate valid at the token's time when that time is at or after its notBefore and before its notAfter, as OpenSSL 3.0.13 counts it. It refuses or cannot check some tokens that `openssl ts -verify` accepts.
- A manifest hashed with blake3 gives exit 2, because the Python standard library does not compute that hash.
- Where the buyer's file lists no-gap requirements, a gap answer under a path longer than 1,024 characters gives exit 2.
- A declaration near the 8 MiB limit can take about 30 seconds to check, and the output lists every check, so a declaration holding very many gap answers gives a long output.

## The validator, version 0.3.2

With jsonschema 4.26.0 on Python 3.13, `schema/validate-0.3.2.py`, version 0.3.2, prints what `schema/validate.py`, version 0.3.1, prints and exits with the same code, apart from the text of a Python traceback, with three exceptions:

- its usage text names `validate-0.3.2.py`;
- where the buyer's file lists no-gap requirements, `read-license` stops with exit 2 at a gap answer under a path longer than 1,024 characters;
- where an input is nested so deeply that version 0.3.1 runs out of Python's recursion depth, version 0.3.2 runs out at the same or a greater depth, or gives the answer; where Python cannot read a file for its depth, version 0.3.2 stops with exit 2 and the line `FILE is nested too deeply to read`.

Against the declaration schema in `schema/`, version 0.3.1 takes time that grows with the square of the input on three kinds of declaration: a long run of spaces after `none` in an answer that does not match the pattern the schema checks it against, a long run of full stops followed by other text in a text entry where `read-license` looks for gap answers, and a list of values of mixed kinds where the schema asks for distinct values. Version 0.3.2 checks these in time that grows in step with their size. Where the buyer's file lists no-gap requirements and a gap answer sits under a long path, the time of `read-license` 0.3.1 also grows with the square of the path's length; version 0.3.2 stops there under the second exception. Measured with Python 3.13 and jsonschema 4.26.0 on one machine:

| Declaration | Command | Version 0.3.1 | Version 0.3.2 |
|---|---|---|---|
| 64,000 spaces between `none` and `x` in `de_identification.residual` | `read-license` | 30.3 s | 0.14 s |
| 1,000,000 spaces, the same | `read-license` | not finished after 300 s | 0.13 s |
| 40,000 full stops between `unknown` and `x` in `de_identification.method` | `read-license` | 5.0 s | 0.12 s |
| 1,000,000 full stops, the same | `read-license` | not finished after 300 s | 0.13 s |
| 8,000 distinct values of mixed kinds in `financial_data.classes` | form check | 17.4 s | 0.55 s |
| 200,000 values, the same | form check | not finished after 300 s | 7.7 s |

This release leaves `schema/validate.py` as sealed with the binding profile.

| File | What it is |
|---|---|
| `TDLS-AI-Validator-0.3.2.sha256` | The SHA-256 of `schema/validate-0.3.2.py` |
| `TDLS-AI-Validator-0.3.2.sha256.tsr` | The RFC 3161 time-stamp token over the SHA-256 of that list |
| `schema/validate-0.3.2.py` | The validator, version 0.3.2 |

### Verify the validator's seal

```
sha256sum -c TDLS-AI-Validator-0.3.2.sha256
```

It prints one line ending in `OK`.

```
openssl ts -verify -data TDLS-AI-Validator-0.3.2.sha256 -in TDLS-AI-Validator-0.3.2.sha256.tsr -CAfile /etc/ssl/certs/DigiCert_Trusted_Root_G4.pem
```

It prints `Verification: OK`, after a line on standard error that names OpenSSL's configuration file.

### Run it

After the install commands under "Validate a declaration", every command of version 0.3.1 runs with the new file name in place of `validate.py`:

```
.venv/bin/python validate-0.3.2.py tdls-ai-vendor-declaration.schema.json example-declaration.json
.venv/bin/python validate-0.3.2.py read-license example-license-reading.json --declaration example-declaration.json
```

## License

Text under Creative Commons Attribution 4.0 International, excluding material quoted from the sources named in Annex B, wherever it appears, and the field names and section headings of the outside specifications in Annex A, in which this license grants nothing and any rights stay with their holders; the schema, example, validator and crosswalk file under the MIT License, which covers the author's own work in those files and no name, heading or text of an outside specification; the cover engraving, created by the author, of a carved neoclassical anthropomorphic mascaron sculpted in high relief, under the same CC BY 4.0 license as the text. A buyer may reproduce Parts 4 and 5 in its own procurement documents with attribution.

The text of the binding profile is under the same Creative Commons Attribution 4.0 International license. Its Specifications Pin may be copied into any agreement without attribution. The files added under `schema/` with the profile are under the MIT License in `schema/LICENSE`, which covers the author's own work in those files and no name, heading or text of an outside specification or of a license form.

The buyer gate's files under `schema/` are under the same MIT License, which covers the author's own work in them. No license here grants anything in DigiCert's certificates: `schema/gate-vectors/roots/digicert-trusted-root-g4.pem` and those inside each `.tsr` file at the top of this repository.

`schema/validate-0.3.2.py` is under the same MIT License, which covers the author's own work in it.

## Cite as

Weeks, A. D. (2026). The Data Licensing Standard for AI (TDLS-AI) v0.1. Sealed on the date in the published time-stamp token. A requirement is cited by short name, version and number, as in TDLS-AI v0.1 R8; a question, as in TDLS-AI v0.1 R8, question 10. The schema (Annex A) is cited by its `$id` and version.
