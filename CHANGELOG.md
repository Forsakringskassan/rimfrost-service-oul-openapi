## 3.0.0 (2026-12-09)

### Breaking changes

-  replace id_typ/id_varde with individ Idtyp in individ search body (FKPOC-1597) ([895fe](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/895fe8a4ebb7907) LisaWedin_Ductus)  

### Features

-  replace id_typ/id_varde with individ Idtyp in individ search body (FKPOC-1597) ([895fe](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/895fe8a4ebb7907) LisaWedin_Ductus)  

### Bug Fixes

-  åtgärda review-kommentarer (FKPOC-1597) ([7fcfe](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/7fcfedfd3348f05) LisaWedin_Ductus)  
-  **deps**  update jackson monorepo ([657e7](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/657e7d8797121c9) renovate[bot])  

### Dependency updates

- update forsakringskassan/.github digest to 1c8b290 ([8e845](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/8e84580da16a21a) renovate[bot])  
### Other changes


## 2.4.1 (2026-11-03)

### Bug Fixes

-  rename /uppgifter/individ to /uppgifter/individ/unassignable and remove assignable parameter ([9d55e](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/9d55e9de3ad8e91) Ulf Slunga)  
-  **deps**  update dependency org.openapitools:jackson-databind-nullable to v0.2.13 ([c4fad](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/c4fad2a19e47a4d) renovate[bot])  

### Dependency updates

- update forsakringskassan/.github digest to 625efb1 ([0cc14](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/0cc14ba61313a44) renovate[bot])  
## 2.4.0 (2026-10-27)

### Features

-  add required aktivitet_id and processvy_url to OperativUppgift (FKPOC-1152) ([cc93c](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/cc93c6801dffc4d) LisaWedin_Ductus)  
-  Add individ search endpoint with SID-filtering to OUL API ([f900e](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/f900e99f33b7ae4) Ulf Slunga)  

### Bug Fixes

-  update workflows and gradle to 9.7.1 (#35) ([f34b0](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/f34b0391ba22cc4) NilsElveros)  
-  make aktivitet_id and processvy_url optional on OperativUppgift (FKPOC-1152) ([cafa4](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/cafa4d310fd88d3) LisaWedin_Ductus)  
-  add statuses filter, make assignable optional, add 501 response ([be554](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/be554ca7a5e5457) Ulf Slunga)  
-  add yrkande_roller filter and yrkande_roll to individ endpoint ([97944](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/979446e3c8c15f6) Ulf Slunga)  
-  **deps**  update jackson monorepo to v2.22.3 ([5dc07](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/5dc0727cb32a145) renovate[bot])  
-  **deps**  update dependency org.openapitools:jackson-databind-nullable to v0.2.12 ([a195a](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/a195a786d4b2708) renovate[bot])  
-  change getUppgifterIndivid from GET with path params to POST with body ([ea498](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/ea498918c0e7a49) Ulf Slunga)  

### Dependency updates

- update forsakringskassan/.github digest to cbd74f1 ([ce87c](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/ce87ce484d500fa) renovate[bot])  
- update gradle to v9.8.1 ([6faa4](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/6faa4dd85df6dbb) renovate[bot])  
- update forsakringskassan/.github digest to bfb01f7 ([f18a8](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/f18a8eaf632ffcf) renovate[bot])  
## 2.3.1 (2026-09-21)

### Dependency updates

- update gradle to v9.7.1 ([527cd](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/527cdd9f2989187) renovate[bot])  
- pin forsakringskassan/.github action to d1349e6 ([0e2e8](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/0e2e854d3af4fad) renovate[bot])  
## 2.3.0 (2026-09-04)

### Features

-  Add support for self-unassigning uppgift ([4b7d8](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/4b7d8fa86f714ed) Lars Persson)  

## 2.2.0 (2026-08-31)

### Features

-  add borttagna_pga_behorighet field to task list responses ([f5354](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/f5354430130a073) LisaWedin_Ductus)  

### Bug Fixes

-  **deps**  update jackson monorepo to v2.22.2 ([820e5](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/820e5d7eb62fff4) renovate[bot])  
-  **deps**  update dependency org.openapitools:jackson-databind-nullable to v0.2.11 ([3cbb6](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/3cbb68e4447a564) renovate[bot])  
-  **deps**  update jackson monorepo to v2.22.1 ([8ec8e](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/8ec8ed17ccd9931) renovate[bot])  
-  Replace npm workflows with gradle workflows ([6dbff](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/6dbff5b435452cd) Lars Persson)  
-  **deps**  update dependency se.fk.gradle:gradle-conventions to v1.18.3 ([4680c](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/4680c16eda8f919) renovate[bot])  

### Dependency updates

- update gradle to v9.7.0 ([ebfdb](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/ebfdb183560f6f3) renovate[bot])  
- update gradle to v9.6.1 ([35eca](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/35ecac0e605f150) renovate[bot])  
### Other changes

**Add 500 response to all endpoints**


[aa41b](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/aa41b13b2795c87) Ulf Slunga *2026-08-03 11:34:59*


## 2.1.0 (2026-06-17)

### Features

-  remove stale handlaggar_id reference from 400 description (FKPOC-833) ([e7511](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/e75115e186a5d1d) Ulf Slunga)  
-  simplify handläggare endpoint to self-only and update API description (FKPOC-833) ([d9355](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/d93558eb63d5347) Ulf Slunga)  
-  add bearer auth security scheme and simplify endpoints (FKPOC-833) ([aad97](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/aad97e55be2a374) Ulf Slunga)  
-  use request body for handläggare id in reassign operation (FKPOC-833) ([607a1](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/607a1652b5566f2) Ulf Slunga)  
-  Add getUppgifterTeam and postUppgiftHandlaggare operations (FKPOC-833) ([94447](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/94447ee3d41f8d7) Ulf Slunga)  

### Bug Fixes

-  **deps**  update jackson monorepo ([6364b](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/6364b4ee0afedd3) renovate[bot])  
-  **deps**  update dependency se.fk.gradle:gradle-conventions to v1.18.2 ([13e36](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/13e3640d40fb22e) renovate[bot])  

## 2.0.1 (2026-05-20)

### Bug Fixes

-  Change group id to avoid collision with classes defined in other OUL openapi spec ([9347a](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/9347a9a1ecd7a74) Lars Persson)  

### Dependency updates

- update gradle to v9.5.1 ([79760](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/79760ee9ab9359b) renovate[bot])  
## 2.0.0 (2026-05-07)

### Breaking changes

-  release 1.0 ([8e220](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/8e2206d72d33ca4) Ulf Slunga)  

### Features

-  release 1.0 ([8e220](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/8e2206d72d33ca4) Ulf Slunga)  

### Bug Fixes

-  status Avbruten ([6c2d9](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/6c2d9fa46b7b74a) Ulf Slunga)  
-  **deps**  update jackson monorepo to v2.21.3 ([18d1f](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/18d1f25ae78060c) renovate[bot])  

### Dependency updates

- update gradle to v9.5.0 ([5c841](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/5c84100b572cb87) renovate[bot])  
## 1.0.0 (2026-04-28)

### Breaking changes

-  release 1.0 ([67c31](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/67c3194def50516) Ulf Slunga)  

### Features

-  release 1.0 ([67c31](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/67c3194def50516) Ulf Slunga)  

### Bug Fixes

-  **deps**  update jackson monorepo to v2.21.2 ([a2409](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/a24090ce9ad234f) renovate[bot])  

## 0.2.4 (2026-04-10)

### Bug Fixes

-  Idtyp för identifiering av handläggare ([d7062](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/d706210bd474ab3) Ulf Slunga)  
-  **deps**  update dependency org.openapitools:jackson-databind-nullable to v0.2.10 ([40a3b](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/40a3bddd299a9e8) renovate[bot])  

### Dependency updates

- update gradle to v9.4.1 ([541eb](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/541eb7a9cb0010a) renovate[bot])  
## 0.2.3 (2026-04-09)

### Bug Fixes

-  Use Idtyp for individ list ([c7ddb](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/c7ddb936fa9a0f0) Lars Persson)  

## 0.2.2 (2026-03-24)

### Bug Fixes

-  individer ist för yrkande ([5618d](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/5618dec80cf4b2b) Ulf Slunga)  

### Dependency updates

- update gradle to v9.4.0 ([a78a5](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/a78a530b2e9ac37) renovate[bot])  
## 0.2.1 (2026-03-03)

### Bug Fixes

-  renaming handlaggning och yrkande ([4697b](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/4697bb75231a3a9) Ulf Slunga)  
-  **deps**  update jackson monorepo to v2.21.1 ([e64ea](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/e64ea7c79758b64) renovate[bot])  
-  removing NPM_TOKEN ([76dee](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/76deee0e917ff21) Tomas Bjerre)  
-  **deps**  update dependency org.openapitools:jackson-databind-nullable to v0.2.9 ([368a6](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/368a6e77912859b) renovate[bot])  
-  **deps**  update jackson monorepo ([fa106](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/fa106394eef1a90) renovate[bot])  

### Dependency updates

- update gradle to v9.3.1 ([dace9](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/dace9cfd5503add) renovate[bot])  
- update gradle to v9.3.0 ([6f6cf](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/6f6cfac5b358d0d) renovate[bot])  
## 0.2.0 (2026-01-09)

### Features

-  Update GetUppgifterHandlaggareResponse with more properties ([7ae06](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/7ae06642c1aef24) Nils Elveros)  

## 0.1.7 (2025-12-18)

### Bug Fixes

-  Döper om Uppgift till OperativUppgift ([95daa](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/95daac77fc753b9) Ulf Slunga)  

## 0.1.6 (2025-12-11)

### Bug Fixes

-  nullable Uppgift ([42aa3](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/42aa34775677f72) Ulf Slunga)  
-  **deps**  update dependency org.openapitools:jackson-databind-nullable to v0.2.8 ([b116d](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/b116da649f43a60) renovate[bot])  

## 0.1.5 (2025-12-02)

### Bug Fixes

-  format date for all dates (#14) ([d988b](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/d988b431bfceab1) NilsElveros)  

## 0.1.4 (2025-11-25)

### Bug Fixes

-  format ids as uuid (#13) ([19475](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/194753fc4fb6db3) NilsElveros)  
-  **deps**  update dependency se.fk.gradle:gradle-conventions to v1.18.1 ([4df9f](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/4df9f1675e1b61a) renovate[bot])  

### Dependency updates

- update gradle to v9.2.1 ([5d964](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/5d9648c7e8accdc) renovate[bot])  
- update gradle to v9.2.0 ([abc54](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/abc548de5d332d5) renovate[bot])  
### Other changes

**Removed unused properties and added kundbehovsfoldeId and regeltyp (#12)**

* Removed unused properties and added kundbehovsfoldeId and regeltyp 
* fix: small fixes to align with the new repo namne 
* Removed version for now 

[c9c25](https://github.com/Forsakringskassan/rimfrost-service-oul-openapi/commit/c9c25ca972af08e) NilsElveros *2025-11-20 12:38:33*


## 0.1.3 (2025-11-11)

### Bug Fixes

-  **deps**  update jackson monorepo to v2.20.1 ([f65c7](https://github.com/Forsakringskassan/rimfrost-operativt-uppgiftslager-api/commit/f65c72a95d0bf0e) renovate[bot])  

### Other changes


## 0.1.2 (2025-11-07)

### Bug Fixes

-  tag OperativtUppgiftslagerController ([3ef23](https://github.com/Forsakringskassan/rimfrost-operativt-uppgiftslager-api/commit/3ef233a8c4285b8) Ulf Slunga)  

## 0.1.1 (2025-11-06)

### Bug Fixes

-  groupid se.fk.rimfrost (#8) ([90b74](https://github.com/Forsakringskassan/rimfrost-operativt-uppgiftslager-api/commit/90b742ab4d25c35) NilsElveros)  
-  Added get operations and refactored to more restful api ([178a9](https://github.com/Forsakringskassan/rimfrost-operativt-uppgiftslager-api/commit/178a942792eaafb) Ulf Slunga)  
-  moving asyncapi-spec to rimfrost-operativt-uppgiftslager-asyncapi ([26389](https://github.com/Forsakringskassan/rimfrost-operativt-uppgiftslager-api/commit/26389993f42ad38) Ulf Slunga)  

## 0.1.0 (2025-10-29)

### Features

-  add async api spec for operativt uppgiftslager (#2) ([4ecd2](https://github.com/Forsakringskassan/rimfrost-operativt-uppgiftslager-api/commit/4ecd29fe9631a80) NilsElveros)  

### Dependency updates

- add renovate.json ([4584e](https://github.com/Forsakringskassan/rimfrost-operativt-uppgiftslager-api/commit/4584e1844900a25) renovate[bot])  
