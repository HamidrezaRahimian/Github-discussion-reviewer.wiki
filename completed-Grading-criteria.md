

##  FACHKOMPETENZ (40 Punkte)

**Die Studierenden kennen die Grundelemente der prozeduralen Programmierung. (10)**

Haben die folgenden Punkte der prozedutalen Programmierung verwendet: 
* [Funktionen](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/blob/main/notebooks/Test4.py)  um es übersichtlicher zu machen 
* Stringverarbeitung, da die Daten die verarbeiten werden Text sind. > Bei der Spelling kontrolle wird zum Beispiel im String gesucht und Fehler ersetzt 
* verschiedene Datentypen und Variablen wie:

`max_hinweis_länge=12`

`aktuelles_format = None`

`eindeutige_codehinweise = []`

`corrected_text = spell(text)`

`data = response.json()`

* Wir haben eigentlich in jeder Datei [if](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/blob/main/notebooks/test7.py), [else](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/blob/main/notebooks/nomark_search_github_discussion_gql.py) , [elif](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/blob/main/notebooks/search_github_discussion_gql_code.py) Kontrilstrukturen verwendet um die logische Struktur umzusetzen. Auch Schleifen haben wir verwenden: [for](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/blob/main/notebooks/nomark_code_extraction_function.py), [for2](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/blob/main/notebooks/text_search_function.py)  
* verschiedene Operatoren, meistens bei  Abfragen mit if/else  und Zuweisungen

`if request.method == 'POST':`

`__name__ == '__main__':`

`if start_index != -1 and end_index != -1:`

`github_username = request.form['username']`

`repository_name = request.form['repository']`

* Auch E/A-Operatoren haben wir, die auf der Website eingegeben werden müssen, um zum GitHub-repository zu kommen und die entsprechende Diskussion auszuwerten.  Anschließend werden die Auswertung ausgegeben.

________
**Sie können die Syntax und Semantik von Python (10)**
* Können wir beides
* Syntax z.B: Einrückung, Kommentare, die einzelnen Anweisungen pro Zeile, Zuweisung von Variablen
* Semantik z.B.: Datentypen wie Liste, Kontrollstrukturen, Schleifen, Funktionen, Bibliotheken   
* Beispiel 
________
**Sie können ein größeres Programm selbständig entwerfen, programmieren und auf Funktionsfähigkeit testen (Das Projekt im Team) (10)**

* Wir haben unser Projekt selbstständig entworfen und die verschiedenen Bestandteile gecoded. Am Ende und beim einfügen von jeder weiteren Funktion haben wir das Programm getestet. Erst wenn es funktioniert hat haben wir weitere Funktionen hinzugefügt. > verschiedene Test.py dateien zeigen unserern 
Fortschritt wobei [test7.py](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/blob/main/notebooks/test7.py) die aktuellste Version ist.

![Commits Pic](https://imgur.com/a/FF8fJO5)
________

 **Sie kennen verschiedene Datenstrukturen und können diese exemplarisch anwenden. (10)**

* verscheiden Datenstrukturen haben wir verwendet
* Datenstrukturen sind zum Beispiel Liste, Tupel, Dictionary, Array, Set

`content = file_data['content']`

`variables = {"owner": username,"repo": repository,"discussionNumber": discussion_number }`

`discussion_data = data.get('data', {}).get('repository', {}).get('discussion', {})`

`discussion_title = discussion_data.get('title', '')`

`discussion_body = discussion_data.get('body', '')`






##  METHODENKOMPETENZ (10 Punkte)
**Die Studierenden können eine Entwicklungsumgebung verwenden um Programme zu erstellen (10)**
 
* Wir haben die beiden Entwicklungsumgebungen vsCode und Jupiter Notebook(GitHub) verwendet, um unser Programm zu verwirklichen
* Da beide miteinander agieren können, haben wir in vsCode den code geschrieben und getestet und dann hochgeladen in GitHub, um so auch unabhängig voneinander gleichzeitig an dem Projekt zu arbeiten.
* Wir haben auch die Git API verwendet.

* ![Git use](https://ibb.co/y0MYczy)





## PERSONALE UND SOZIALE KOMPETENZ (20 Punkte)

 **Die Studierenden können ihre Software erläutern und begründen. (5)**
* Wir haben beim Vortrag einzelne Codebestandteile erläutert und auch in den [Discussions](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/discussions/3) sind ein  paar Dinge erläutert.


 **Sie können existierenden Code analysieren und beurteilen. (5)**
* Wir hatten zum Beispiel ein Problem bei der Spelling-Funktion durch das das laden der Website mit den Ausgaben fast 1 Minute gedauert hat. Nach analyse das Codes ist aufgefallen, das Spelling jedes Wort einzeln durchgeht und deswegen so lange braucht. > Abändern des Codes hat das Problem gelöst.

 **Sie können sich selbstständig in Entwicklungsumgebungen und Technologien einarbeiten und diese zur Programmierung und Fehlerbehebung einsetzen. (10)**

* Wir haben gelernt wie man [zugriff](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/blob/main/notebooks/Test.py) auf die GitHub Repository bekommt mittels API. das sogar auf 2 unterschiedliche Arten, da die 2, für unseren Zweck besser geeignet ist
* Wir haben gelernt wie man Python und HTML/CSS zusammenbringt, um die Website zu starten
* Wir haben verschiedene Bibliotheken passend zu unserem Code eingebunden
* Wir haben vsCode und Jupiter Notebook verwendet. Beides sind Entwicklungsumgebungen (Integrated Development Environments, IDEs). Beide können miteinander aggieren


## ÜBERGREIFENDE HANDLUNGSKOMPETENZ (30 Punkte)

 **Die Studierenden können eigenständig Problemstellungen der Praxis analysieren und zu deren Lösung Programme entwerfen (30)**

* Unsere [Problemstellung](https://github.com/HamidrezaRahimian/Github-discussion-reviewer/blob/main/README.md) hatte mit den GitHUb-Discussions zu tun, denn oftmals hatte man verschiedene Rechtschreibfehler drinnen oder Formatfehler bei der einbindung für code > Dafür haben wir eine Website gebaut, die uns den auf Rechtschreibung korrigierten Text ausgibt und uns code/möglichen code zeigt, damit wir schauen können, ob dass wirklich code ist oder nicht.



##  Kenntnisse in prozeduraler Programmierung:

 - Algorithmenbeschreibung
 - Datentypen
 - E/A-Operationen und Dateiverarbeitung
 - Operatoren
 - Kontrollstrukturen
 - Funktionen
 - Stringverarbeitung
 - Strukturierte Datentypen
