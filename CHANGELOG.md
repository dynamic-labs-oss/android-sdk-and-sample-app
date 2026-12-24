# Changelog

## [1.10.0] - 2026-12-24

### Features

- **business-accounts:** request ownership repair (#101)

### Fixes

- **webview:** append load telemetry parameters (#104)


## [1.9.0] - 2026-12-16

### Features

- **sdk:** inject native device fingerprint into the webview (#98)
- **sdk:** support headless external wallet connections (#95)
- **tron:** approvalQuorum on sendBalance + webview 5.19.0 (#91)

### Fixes

- restore wallet app handoff and show signing recovery errors (#96)
- **sdk:** allow null intent on terminal business-account proposals (#99)


## [1.8.0] - 2026-11-10

### Features

- **policies:** add governed account policy layer update (#88)
- **tron:** add TronModule bridge and EmbeddedWalletChain.Tron (#63)

### Fixes

- **step-up:** one verification for export and sign, step-up before passkey registration (#89)
- **passkey:** ask for a discoverable credential when registering (#90)


## [1.7.2] - 2026-11-07

### Fixes

- **waas:** stop bridge requests from hanging after the ack (#87)


## [1.7.1] - 2026-11-02

### Fixes

- **passkeys:** serialize credential calls, dedupe handler registration, typed errors (#85)


## [1.7.0] - 2026-11-02

### Features

- **delegation:** add password param to delegateKeyShares (#84)

