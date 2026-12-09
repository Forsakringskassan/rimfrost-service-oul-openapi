# Krav — Operativt uppgiftslager OpenAPI

## FKPOC-1597 — Idtyp i sökbodyn för individuppgifter (3.0.0)

### Bakgrund

Identitet (typ + värde) beskrivs med komponenten `Idtyp { typId, varde }` i Rimfrosts kontrakt. Bodyn i `POST /uppgifter/individ/unassignable` hade i stället de platta fälten `id_typ`/`id_varde`. Normen och övriga avvikare beskrivs i berättelsen FKPOC-1596.

### Krav

- **IDN-FR-01.1** En identitet (typ + värde) i ett request- eller response-body ska beskrivas med komponenten `Idtyp`, som har de obligatoriska strängfälten `typId` och `varde`.
- **IDN-FR-01.2** Ett schema som innehåller en identitet ska referera till `Idtyp` (`$ref`) under ett beskrivande fältnamn, i stället för att ha platta identitetsfält.
- **IDN-FR-01.3** Beskrivningstexter (description, felmeddelanden) ska använda namnen `typId`/`varde`.
- **IDN-FR-02.1** Bodyn i `POST /uppgifter/individ/unassignable` (`PostUppgifterIndividUnassignableRequest`) ska ha det obligatoriska fältet `individ` av typen `Idtyp` i stället för `id_typ`/`id_varde`. `statuses` behålls oförändrat.
- **IDN-FR-02.2** Kontraktet släpps som en ny major-version (3.0.0) med en CHANGELOG-post som beskriver den brytande ändringen.
