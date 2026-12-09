# Maldives: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the Maldives' case law, which global-law reads at `maldives/national/caselaw/`.

Decisions of the High Court of the Maldives (ދިވެހިރާއްޖޭގެ ހައިކޯޓު) as the Court publishes them at highcourt.gov.mv: its judgments (1980 on), orders, procedural decisions, leave decisions, the registrar's decisions and the reviews of the registrar's decisions, in Dhivehi. One file per decision and one commit per decision, in date order, dated the day the Court's list gives. The text is the text layer of the PDF the Court publishes; scanned PDFs (most decisions before 2009) have none and are left out for now. Protected cases (family, children, sexual offences, health) are left out.

Layout: `high-court/<year>/<case-number>[-<kind>].md`, each with YAML front matter (court, date, number, url, source, kind, parties, court below, judges).

Currently: 5,553 decisions from 2008-10-02 to 2026-12-09, 57.8% of the 9,607 the High Court lists (7,066 judgments, 619 orders, 155 procedural decisions, 151 leave decisions, 1,167 registrar's decisions, 467 reviews of registrar's decisions); 4,054 held back (3,074 no text layer, 387 sexual offence, 371 family, 153 no date in the list, 34 minor, 26 PDF not available, 9 no PDF listed).

The Supreme Court of the Maldives (supremecourt.mv) is not included: its site answers automated requests with a security checkpoint.
