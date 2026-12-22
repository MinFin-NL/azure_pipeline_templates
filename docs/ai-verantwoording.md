# Verantwoording inzet van generatieve AI in azure_pipeline_templates

**Verantwoording in het kader van het Overheidsbreed Standpunt Generatieve AI, getoetst aan het
stappenplan uit de bijbehorende handreiking**

Dit document verantwoordt het gebruik van generatieve AI in deze Proof of Concept (PoC). Voor
een beknopte samenvatting (in het Engels), zie [`DISCLAIMER.md`](../DISCLAIMER.md).

## Beschrijving van de PoC en de rol van AI

Deze repository bevat Azure DevOps-pipelinetemplates die meerdere projecten kunnen delen. De
eerste template ruimt na een deploy oude container-images en revisies op. Zie de
[`README.md`](../README.md) voor de opzet en werking.

Generatieve AI speelt alleen een rol **bij het bouwen**. De code en de documentatie zijn
grotendeels gegenereerd met de AI-assistant Claude Code (Anthropic). De templates zelf bevatten
geen AI: het zijn vaste scripts die Azure CLI-opdrachten uitvoeren en geen taalmodel aanroepen.

**Verantwoordelijkheid voor commits.** Ga ervan uit dat elke commit in deze repository met
behulp van Claude Code tot stand is gekomen, ook als dat niet apart in de commit staat. De
persoon die de commit maakt, blijft verantwoordelijk voor de inhoud: die heeft de wijziging
beoordeeld en goedgekeurd voordat die in de repository is opgenomen. De mens blijft
eindverantwoordelijk; de AI is een hulpmiddel.

**Scope-grens.** Deze verantwoording betreft uitsluitend de PoC en het testen ervan. Gebruik in
productie valt **buiten de huidige scope** en vereist aanvullende toetsing, waaronder een
beoordeling tegen de BIO (Baseline Informatiebeveiliging Overheid).

## Verantwoording per stappenplan

Hieronder volgen we het globale stappenplan uit hoofdstuk 4 van de
[Overheidsbrede handreiking verantwoorde inzet van generatieve AI](https://open.overheid.nl/documenten/9c273b71-cebb-4e11-b06f-fa20f7b4b90e/file).

### 1) Doel en toepassingsgebied

*Doel (AI-aspect):* onderzoeken of we met behulp van generatieve AI verantwoord herbruikbare
pipelinetemplates kunnen bouwen.

*Toepassingsgebied:* de ontwikkeling van deze PoC en het testen ervan. Niet in scope: gebruik in
productie.

### 2) Zorg voor de juiste mensen en vaardigheden

Wie een wijziging beoordeelt, moet Azure DevOps, Azure Container Apps en Azure Container
Registry goed genoeg kennen om te zien wat een script verwijdert. Meekijken en verbeteringen
voorstellen kan via GitHub, zie [`CONTRIBUTING.md`](../CONTRIBUTING.md).

### 3) Creëer een (generatieve) AI-governance structuur

Het werk gebeurt in opdracht van het Innovatieteam van het Ministerie van Financiën. Als
beleidsmatige leidraad gelden het
[Overheidsbreed standpunt voor de inzet van generatieve AI](https://open.overheid.nl/documenten/bc03ce31-0cf1-4946-9c94-e934a62ebe73/file)
en de bijbehorende
[handreiking](https://open.overheid.nl/documenten/9c273b71-cebb-4e11-b06f-fa20f7b4b90e/file).

Concrete governance-maatregelen:

- Elke commit geldt als met AI gegenereerd; de persoon die de commit maakt, is verantwoordelijk
  voor de inhoud (zie hierboven).
- Commits en pushes gebeuren alleen op uitdrukkelijk verzoek van de ontwikkelaar, nooit
  automatisch door de AI-assistant.
- Pipelines verwijzen naar een vaste tag. Een wijziging komt daardoor pas in een project terecht
  als iemand daar de tag aanpast.
- Voor transparantie is de code gepubliceerd onder een open licentie ([EUPL-1.2](../LICENSE));
  reageren kan via GitHub-issues.

### 4) Risicoanalyse

#### a. Voldoen aan de EU AI-verordening

Claude Code is gereedschap; de verplichtingen vallen primair op de aanbieder (Anthropic).
Anthropic heeft de
[General Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai)
van de EU ondertekend. De templates bevatten zelf geen AI-systeem.

#### b. AVG en DPIA

De templates zijn niet bedoeld om persoonsgegevens te verwerken. Ze lezen namen en
configuratie van container-apps, images en tags. Resourcenamen komen in het logboek van de
pipeline terecht; zet daar dus geen persoonsgegevens in.

#### c. BIO en beveiligingseisen

De opruimtemplate draait met de rechten van een service connection en kan images verwijderen. De
[`README.md`](../README.md) beschrijft welke rechten nodig zijn; geef niet meer dan dat. Gebruik
in productie vereist een volledige toetsing aan de geldende beveiligingseisen.

#### d. Datadeling met de AI-aanbieder

Bij het bouwen kan de AI-assistant de code zien, en ook de uitvoer van opdrachten waarmee de
templates worden getest. Daarin kunnen namen van Azure-resources staan. Geheimen,
persoonsgegevens en vertrouwelijke documenten worden niet aan de assistant gegeven. Daarnaast is
de opt-out voor modeltraining aangezet.

#### e. Risico op "schijnzekerheid"

Code en documentatie die er verzorgd uitzien, kunnen toch fouten bevatten. Het grootste risico is
dat een project de opruimtemplate overneemt zonder die te testen, en images kwijtraakt die nog
nodig zijn. Test een template daarom eerst op resources die je kunt missen.

#### f. Kwaliteitsrisico: onjuiste of onveilige gegenereerde code

De persoon die commit, beoordeelt de wijziging. De opruimtemplate is daarnaast zo gebouwd dat
een fout zo min mogelijk schade geeft:

- images die een actieve revisie of een job in de subscription gebruikt, blijven staan;
- als niet is vast te stellen welke images in gebruik zijn, wordt er niets verwijderd;
- als de manifesten van een repository niet zijn op te vragen, worden ze niet verwijderd.

Dit gedrag is getest met een nagebootste Azure CLI. De template heeft nog niet in een echte
pipeline gedraaid, en de repository bevat nog geen geautomatiseerde tests. Dat zijn
aandachtspunten voor een vervolg.

#### g. Auteursrecht op bronnen als input

De repository bevat geen code die bewust van derden is overgenomen. Wie code of tekst van anderen
wil toevoegen, gaat eerst na of de licentie dat toestaat.

#### h. Uitlegbaarheid / gevaar op "black box"

De templates zijn openbaar en leesbaar. Commentaar in de code legt uit wat elke stap doet en
waarom, en het logboek van de pipeline laat zien welke tags en manifesten zijn verwijderd.

#### i. AI-geletterdheid van betrokken medewerkers

Deze verantwoording is openbaar. De README en de disclaimer melden dat de code grotendeels met AI
is gemaakt, zodat gebruikers dat kunnen meewegen.

### 5) Generatieve AI inkopen of bouwen

#### a. Vendor lock-in

Op dit moment wordt uitsluitend Claude Code gebruikt. De templates (YAML en Bash) hebben geen
afhankelijkheid van die AI-assistant; een andere assistant kan in een vervolg worden ingezet.

#### b. Keuze voor de AI-assistant

Voor het bouwen is gekozen voor Claude Code (Anthropic), een aanbieder die de EU General Purpose
AI Code of Practice heeft ondertekend.
