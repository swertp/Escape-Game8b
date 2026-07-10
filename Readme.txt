```python
import json

def shift(lst, n):
    return lst[n:] + lst[:n]

p1_base = [
    {"label": "1. Das Metrum:", "q": "Welches Metrum (Versmaß) bestimmt den Rhythmus in Zeile 1? ('Sehr WEIT ist DIEse NACHT...')", "opts": [("T", "Trochäus (betont - unbetont)"), ("J", "Jambus (unbetont - betont)"), ("D", "Daktylus (betont - unbetont - unbetont)")], "ans": "J"},
    {"label": "2. Rhetorische Figur A:", "q": "Welches sprachliche Bild liegt in Strophe 1, Vers 4 vor ('...Fenster... blinzeln mit den Lidern')?", "opts": [("P", "Personifikation"), ("H", "Hyperbel"), ("N", "Neologismus")], "ans": "P"},
    {"label": "3. Rhetorische Figur B:", "q": "Welches sprachliche Mittel eröffnet Strophe 2 ('Wie Aderwerk...')?", "opts": [("M", "Metapher"), ("V", "Vergleich"), ("S", "Symbol")], "ans": "V"},
    {"label": "4. Das Reimschema:", "q": "Welches Reimschema liegt in der ersten Strophe vor? (schein/Untergang/entlang/klein)", "opts": [("K", "Kreuzreim (abab)"), ("P", "Paarreim (aabb)"), ("U", "Umarmender Reim (abba)")], "ans": "U"}
]

p2_base = [
    {"label": "Charakter A:", "q": "Ein arroganter schottischer Tiefbauingenieur, der es nervlich nicht ertragen kann, bei einer Partie zu verlieren.", "opts": [("B", "Dr. B."), ("C", "Mirko Czentovic"), ("E", "Der Ich-Erzähler"), ("M", "McConnor")], "ans": "M"},
    {"label": "Charakter B:", "q": "Wuchs als ungebildeter, schwerfälliger Waisenjunge auf, der sich das Schachspiel aneignete, indem er jahrelang stumm zuschah.", "opts": [("C", "Mirko Czentovic"), ("B", "Dr. B."), ("E", "Der Ich-Erzähler"), ("P", "Der Pfarrer")], "ans": "C"},
    {"label": "Charakter C:", "q": "Leitete eine Kanzlei, die Vermögenswerte für den österreichischen Klerus und die kaiserliche Familie verwaltete.", "opts": [("E", "Der Ich-Erzähler"), ("C", "Mirko Czentovic"), ("B", "Dr. B."), ("M", "McConnor")], "ans": "B"},
    {"label": "Charakter D:", "q": "Ein österreichischer Emigrant, der aus Neugier psychologische Phänomene studiert und das Duell auf dem Schiff beobachtet.", "opts": [("E", "Der Ich-Erzähler"), ("M", "McConnor"), ("B", "Dr. B."), ("C", "Mirko Czentovic")], "ans": "E"},
    {"label": "Psychologie:", "q": "Welcher psychologische Fachbegriff wird in der Novelle zentral thematisiert (absolute, einseitige Fokussierung auf nur eine Sache)?", "opts": [("S", "Schizophrenie"), ("M", "Monomanie"), ("K", "Klaustrophobie"), ("D", "Depression")], "ans": "M"}
]

p3_texts = [
    {"text": "\"Berlin. Gestern um 8:30 Uhr kam es auf der A100 zu einer Vollsperrung. Grund war ein umgekippter LKW. Es gab keine Verletzten.\"", "ans": "1", "type": "Nachricht"},
    {"text": "\"Der Schweiß tropft von der Stirn des Feuerwehrmanns. Seit 14 Stunden kämpft er gegen die Flammen. Ein Einblick in das harte Leben der Retter.\"", "ans": "3", "type": "Reportage"},
    {"text": "\"Es ist ein absoluter Skandal, dass die Stadtverwaltung den Bau des Jugendzentrums erneut verschoben hat. Hier muss endlich gehandelt werden!\"", "ans": "4", "type": "Kommentar"},
    {"text": "\"Haben Sie schon mal versucht, im Halbdunkeln einen USB-Stick beim ersten Versuch richtig herum einzustecken? Ein alltägliches Drama in drei Akten...\"", "ans": "5", "type": "Glosse"},
    {"text": "\"Redaktion: Frau Ministerin, warum haben Sie dem neuen Gesetz zugestimmt?<br>Ministerin: Weil es längst überfällig war.\"", "ans": "6", "type": "Interview"},
    {"text": "\"Nach dem Brand im Gewerbegebiet äußerte sich heute der Bürgermeister. Das Feuer war gestern gegen 8 Uhr ausgebrochen. Die Brandursache wird noch ermittelt.\"", "ans": "2", "type": "Bericht"}
]
p3_opts = [("1", "1"), ("2", "2"), ("3", "3"), ("4", "4"), ("5", "5"), ("6", "6")]

p4_base = [
    {"text": "Mir ist aufgefallen, dass du die Plakatgestaltung heute komplett allein übernommen hast, ohne uns nach unserer Meinung zu fragen.", "ans": "Stufe 1"},
    {"text": "Ich fühle mich dabei übergangen und ärgere mich ziemlich.", "ans": "Stufe 2"},
    {"text": "Mir ist Verlässlichkeit und Zusammenarbeit in unserer Gruppe sehr wichtig, damit alle lernen.", "ans": "Stufe 3"},
    {"text": "Könnten wir beim nächsten Mal die Aufgaben gemeinsam im Team aufteilen, bevor jemand anfängt?", "ans": "Stufe 4"}
]

# 8 groups -> each group gives exactly one digit for the two 4-digit locks
# Lock 1 (Left): 8 - 4 - 1 - 3
# Lock 2 (Right): 6 - 2 - 7 - 5
clues = [
    "Teil 1/8 (LINKES Schloss): Die 1. Stelle lautet: 8",
    "Teil 2/8 (LINKES Schloss): Die 2. Stelle lautet: 4",
    "Teil 3/8 (LINKES Schloss): Die 3. Stelle lautet: 1",
    "Teil 4/8 (LINKES Schloss): Die 4. Stelle lautet: 3",
    "Teil 5/8 (RECHTES Schloss): Die 1. Stelle lautet: 6",
    "Teil 6/8 (RECHTES Schloss): Die 2. Stelle lautet: 2",
    "Teil 7/8 (RECHTES Schloss): Die 3. Stelle lautet: 7",
    "Teil 8/8 (RECHTES Schloss): Die 4. Stelle lautet: 5"
]

groups_data = {}

for i in range(8):
    g_p1 = shift(p1_base, i % 4)
    p1_code = "".join([x["ans"] for x in g_p1])

    g_p2 = shift(p2_base, i % 5)
    p2_code = "".join([x["ans"] for x in g_p2])

    g_p3 = shift(p3_texts, i % 6)
    p3_code = "".join([x["ans"] for x in g_p3])

    g_p4 = shift(p4_base, i % 4)
    letters = ["A", "B", "C", "D"]
    correct_order = ["", "", "", ""]
    for idx, item in enumerate(g_p4):
        if "Stufe 1" in item["ans"]: correct_order[0] = letters[idx]
        elif "Stufe 2" in item["ans"]: correct_order[1] = letters[idx]
        elif "Stufe 3" in item["ans"]: correct_order[2] = letters[idx]
        elif "Stufe 4" in item["ans"]: correct_order[3] = letters[idx]
    p4_code = "".join(correct_order)

    groups_data[str(i+1)] = {
        "p1": {"items": g_p1, "code": p1_code},
        "p2": {"items": g_p2, "code": p2_code},
        "p3": {"texts": g_p3, "opts": p3_opts, "code": p3_code},
        "p4": {"sentences": g_p4, "code": p4_code},
        "master": f"{p1_code}-{p2_code}-{p3_code}-{p4_code}",
        "clue": clues[i]
    }

json_str = json.dumps(groups_data, ensure_ascii=False)

html_content = f"""<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Escape Game: Das Vermächtnis des Chefredakteurs</title>
    <style>
        *, *::before, *::after {{
            box-sizing: border-box;
        }}
        body {{
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #0f172a;
            color: #f8fafc;
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }}
        .container {{
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }}
        header {{
            background-color: #1e293b;
            padding: 20px;
            border-bottom: 4px solid #38bdf8;
            border-radius: 8px;
            text-align: center;
            margin-bottom: 30px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }}
        h1 {{
            margin: 0;
            font-size: 24pt;
            color: #38bdf8;
            text-transform: uppercase;
            letter-spacing: 2px;
        }}
        .subtitle {{
            font-size: 11pt;
            color: #94a3b8;
            margin-top: 5px;
        }}
        .timer-box {{
            font-size: 20pt;
            font-weight: bold;
            color: #ef4444;
            background-color: #111827;
            padding: 10px 20px;
            border-radius: 5px;
            display: inline-block;
            margin-top: 15px;
            border: 1px solid #ef4444;
            font-family: monospace;
        }}
        .screen {{
            display: none;
            background-color: #1e293b;
            border-radius: 8px;
            padding: 30px;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.3);
            position: relative;
            padding-bottom: 60px;
        }}
        .screen.active {{
            display: block;
        }}
        .btn {{
            background-color: #0284c7;
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 12pt;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.2s;
            display: inline-block;
            text-decoration: none;
            font-weight: bold;
        }}
        .btn:hover {{
            background-color: #0369a1;
        }}
        .btn-success {{
            background-color: #10b981;
        }}
        .btn-success:hover {{
            background-color: #059669;
        }}
        .grid-dashboard {{
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }}
        .card {{
            background-color: #334155;
            border: 2px solid #475569;
            border-radius: 8px;
            padding: 20px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.2s, border-color 0.2s;
        }}
        .card:hover {{
            transform: translateY(-5px);
            border-color: #38bdf8;
        }}
        .card.solved {{
            border-color: #10b981;
            background-color: #064e3b;
        }}
        .card h3 {{
            margin-top: 0;
            color: #e2e8f0;
        }}
        .status-badge {{
            display: inline-block;
            padding: 5px 10px;
            border-radius: 12px;
            font-size: 9pt;
            font-weight: bold;
            margin-top: 10px;
        }}
        .status-locked {{ background-color: #ef4444; color: white; }}
        .status-solved {{ background-color: #10b981; color: white; }}
        
        .puzzle-input {{
            background-color: #0f172a;
            border: 2px solid #475569;
            color: white;
            padding: 10px;
            font-size: 14pt;
            border-radius: 5px;
            width: 100%;
            max-width: 350px;
            text-align: center;
            margin-bottom: 15px;
            text-transform: uppercase;
        }}
        .puzzle-input:focus {{
            border-color: #38bdf8;
            outline: none;
        }}
        .feedback {{
            margin-top: 15px;
            font-weight: bold;
            min-height: 24px;
        }}
        .feedback.error {{ color: #f87171; }}
        .feedback.success {{ color: #4ade80; }}
        
        .poem-box {{
            background-color: #0f172a;
            padding: 20px;
            border-left: 4px solid #f59e0b;
            font-family: 'Georgia', serif;
            font-style: italic;
            margin-bottom: 20px;
            white-space: pre-line;
            border-radius: 0 8px 8px 0;
        }}
        
        .snippet-box {{
            background-color: #0f172a;
            padding: 15px;
            border-radius: 6px;
            margin-bottom: 15px;
            border: 1px solid #475569;
        }}
        
        select {{
            background-color: #334155;
            color: white;
            border: 1px solid #475569;
            padding: 8px;
            border-radius: 4px;
            font-size: 11pt;
            margin-top: 5px;
            width: 100%;
        }}

        .master-lock-section {{
            margin-top: 40px;
            padding: 25px;
            background-color: #111827;
            border: 2px dashed #f59e0b;
            border-radius: 8px;
            text-align: center;
        }}
        
        .flex-buttons {{
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
            gap: 10px;
        }}
        
        ol, ul {{
            padding-left: 20px;
        }}
        li {{
            margin-bottom: 10px;
        }}

        .copyright {{
            position: absolute;
            bottom: 15px;
            left: 0;
            width: 100%;
            text-align: center;
            font-size: 9pt;
            color: #64748b;
            border-top: 1px solid #334155;
            padding-top: 10px;
        }}

        .analog-code-box {{
            font-size: 20pt;
            font-weight: bold;
            color: #ffffff;
            margin: 20px auto;
            background-color: #0f172a;
            padding: 25px;
            border-radius: 8px;
            display: block;
            border: 3px solid #10b981;
            box-shadow: 0 0 15px rgba(16, 185, 129, 0.4);
            text-align: center;
            letter-spacing: 1px;
        }}
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Mission: Sonderausgabe</h1>
        <div class="subtitle">Das kooperative Deutsch-Escape-Game (Zwei-Schlösser-Edition)</div>
        <div id="group-display-name" style="color: #f59e0b; font-weight: bold; margin-top: 10px; font-size: 14pt;"></div>
        <div id="timerDisplay" class="timer-box" style="display: none;">70:00</div>
    </header>

    <div id="screen-group-select" class="screen active">
        <h2>System-Login</h2>
        <p>Willkommen in der Redaktion! Um zu garantieren, dass euer Wissen umfassend geprüft wird, hat Herr Morgenstern für jede der 8 Gruppen <strong>individuelle Aufgaben und Codes</strong> generiert. Abschreiben ist also zwecklos!</p>
        <p>Bitte wählt eure zugewiesene Gruppennummer aus, um das Spiel zu starten:</p>
        <div style="text-align: center; margin-top: 30px;">
            <select id="group-dropdown" class="puzzle-input" style="max-width: 300px;">
                <option value="1">Wir sind Gruppe 1</option>
                <option value="2">Wir sind Gruppe 2</option>
                <option value="3">Wir sind Gruppe 3</option>
                <option value="4">Wir sind Gruppe 4</option>
                <option value="5">Wir sind Gruppe 5</option>
                <option value="6">Wir sind Gruppe 6</option>
                <option value="7">Wir sind Gruppe 7</option>
                <option value="8">Wir sind Gruppe 8</option>
            </select>
            <br><br>
            <button class="btn btn-success" onclick="confirmGroup()">Gruppe bestätigen & Einweisung lesen</button>
        </div>
        <div class="copyright">CC By Frank Pradel</div>
    </div>

    <div id="screen-intro" class="screen">
        <h2>Der Vorfall in der Redaktion</h2>
        <p>Guten Tag, Redaktionsteam! Ihr steht vor einer riesigen Herausforderung. Die finale Druckdatei unserer Schülerzeitung für dieses Halbjahr ist fertig. Sie enthält eure besten Arbeiten zu <strong>Stadtgedichten</strong>, der <strong>Schachnovelle</strong> und euren packenden <strong>journalistischen Texten</strong>.</p>
        <p>Doch euer Chefredakteur, Herr Morgenstern, hat die Datei auf dem Redaktionsrechner versteckt. Er hinterließ eine Nachricht:</p>
        <div class="poem-box" style="border-left-color: #38bdf8;">
            "Ein gutes Team zeichnet sich nicht nur durch Fachwissen aus, sondern durch Zusammenhalt, Fairness und logisches Denken. Beweist, dass ihr die Themen des Halbjahres meistert. Knackt eure vier gruppenspezifischen Teilschlösser, um euren Master-Code zu generieren. 
            <br><br>Aber Achtung: Keine Gruppe kann das Geheimnis alleine lüften! Die Schatztruhe im Raum ist mit **ZWEI vierstelligen Zahlenschlössern** gesichert. Das bedeutet, es werden exakt 8 Ziffern benötigt. Jede der 8 Gruppen besitzt nach dem Lösen genau EINE Ziffer. Arbeitet zusammen, um die Truhe zu knacken! Die Druckerei wartet – ihr habt exakt 70 Minuten!"
        </div>
        <p><strong>Spielhinweise:</strong><br>
        - Arbeitet in eurer Kleingruppe zusammen. Lest die Texte gründlich.<br>
        - Jedes gelöste Rätsel liefert euch ein Element für euren persönlichen Master-Code im Dashboard.<br>
        - Habt ihr euren Master-Code geknackt, schaltet ihr euren exklusiven Ziffern-Beitrag für die Klasse frei.</p>
        <div style="text-align: center; margin-top: 30px;">
            <button class="btn" onclick="startGame()">Timer starten & Rätsel beginnen</button>
        </div>
        <div class="copyright">CC By Frank Pradel</div>
    </div>

    <div id="screen-dashboard" class="screen">
        <h2>Redaktions-Dashboard</h2>
        <p>Wählt eine Station aus, um das jeweilige Rätsel zu lösen. Die Reihenfolge ist beliebig.</p>
        
        <div class="grid-dashboard">
            <div id="card-1" class="card" onclick="openPuzzle(1)">
                <h3>Station 1: Stadtlyrik</h3>
                <p>Die Formanalyse des Expressionismus.</p>
                <span id="badge-1" class="status-badge status-locked">Gesperrt</span>
            </div>
            <div id="card-2" class="card" onclick="openPuzzle(2)">
                <h3>Station 2: Schachnovelle</h3>
                <p>Die psychologische Profilierung.</p>
                <span id="badge-2" class="status-badge status-locked">Gesperrt</span>
            </div>
            <div id="card-3" class="card" onclick="openPuzzle(3)">
                <h3>Station 3: Journalismus</h3>
                <p>Das große Ressort-Chaos.</p>
                <span id="badge-3" class="status-badge status-locked">Gesperrt</span>
            </div>
            <div id="card-4" class="card" onclick="openPuzzle(4)">
                <h3>Station 4: Werte & Umgang</h3>
                <p>Der Leitfaden zur Konfliktlösung.</p>
                <span id="badge-4" class="status-badge status-locked">Gesperrt</span>
            </div>
        </div>

        <div class="master-lock-section">
            <h3>Master-Safe eurer Gruppe</h3>
            <p>Tragt hier eure vier Lösungsbausteine ein, um das Teil-Geheimnis zu lüften!</p>
            <input type="text" id="masterInput" class="puzzle-input" placeholder="CODE1-CODE2-CODE3-CODE4">
            <br>
            <button class="btn btn-success" onclick="checkMasterCode()">Safe öffnen</button>
            <div id="masterFeedback" class="feedback"></div>
        </div>
        <div class="copyright">CC By Frank Pradel</div>
    </div>

    <div id="screen-puzzle-1" class="screen">
        <h2>Station 1: Die Formanalyse (Stadtlyrik)</h2>
        <p>Herr Morgenstern hat einen Ausschnitt aus Georg Heyms expressionistischem Gedicht "Die Stadt" (1911) hinterlegt. Lest aufmerksam:</p>
        
        <div class="poem-box">
            Sehr weit ist diese Nacht. Und Wolkenschein
            Zerreißet vor des Mondes Untergang.
            Und tausend Fenster stehn die Nacht entlang
            Und blinzeln mit den Lidern, rot und klein.

            Wie Aderwerk gehn Straßen durch die Stadt,
            Unzählig Menschen schwemmen aus und ein.
            Und ewig stumpfer Sinn von Sein und Nichtsein
            Wirkt in sich drinnen, dumpf und blind und matt.
        </div>

        <p>Löst die folgenden vier Teilaufgaben. Eure Aufgaben wurden vom System für eure Gruppe spezifisch gemischt.</p>
        
        <div id="p1-dynamic-content"></div>

        <div style="text-align: center; margin-top: 20px;">
            <p>Tragt die 4 Buchstaben in der exakten Reihenfolge der Fragen ein:</p>
            <input type="text" id="input-p1" class="puzzle-input" placeholder="4 Buchstaben">
            <br>
            <button class="btn" onclick="checkPuzzle1()">Code prüfen</button>
            <div id="feedback-p1" class="feedback"></div>
        </div>

        <div class="flex-buttons">
            <button class="btn" style="background-color: #64748b;" onclick="backToDashboard()">Zurück zum Dashboard</button>
        </div>
        <div class="copyright">CC By Frank Pradel</div>
    </div>

    <div id="screen-puzzle-2" class="screen">
        <h2>Station 2: Die psychologische Profilierung</h2>
        <p>In der <em>Schachnovelle</em> prallen extreme Psychen aufeinander. Ordnet die folgenden Beschreibungen den korrekten Figuren oder Begriffen zu.</p>
        
        <div id="p2-dynamic-content"></div>

        <div style="text-align: center; margin-top: 20px;">
            <p>Fügt die fünf korrekten Lösungsbuchstaben der Reihe nach zusammen:</p>
            <input type="text" id="input-p2" class="puzzle-input" placeholder="5 Buchstaben">
            <br>
            <button class="btn" onclick="checkPuzzle2()">Code prüfen</button>
            <div id="feedback-p2" class="feedback"></div>
        </div>

        <div class="flex-buttons">
            <button class="btn" style="background-color: #64748b;" onclick="backToDashboard()">Zurück zum Dashboard</button>
        </div>
        <div class="copyright">CC By Frank Pradel</div>
    </div>

    <div id="screen-puzzle-3" class="screen">
        <h2>Station 3: Das große Ressort-Chaos</h2>
        <p>Der Praktikant hat sechs völlig unterschiedliche Texte durcheinandergebracht. Ordnet den 6 Ausschnitten die exakt passende journalistische Textform zu. Die Ziffernfolge ergibt euren dritten Code.</p>
        <p><strong>Ziffern:</strong> 1=Nachricht | 2=Bericht | 3=Reportage | 4=Kommentar | 5=Glosse | 6=Interview</p>

        <div class="grid-dashboard" style="grid-template-columns: 1fr; gap: 15px;" id="p3-dynamic-content">
        </div>

        <div style="text-align: center; margin-top: 20px;">
            <input type="text" id="input-p3" class="puzzle-input" placeholder="6-stellige Zahlenfolge">
            <br>
            <button class="btn" onclick="checkPuzzle3()">Code prüfen</button>
            <div id="feedback-p3" class="feedback"></div>
        </div>

        <div class="flex-buttons">
            <button class="btn" style="background-color: #64748b;" onclick="backToDashboard()">Zurück zum Dashboard</button>
        </div>
        <div class="copyright">CC By Frank Pradel</div>
    </div>

    <div id="screen-puzzle-4" class="screen">
        <h2>Station 4: Der Leitfaden zur Konfliktlösung</h2>
        <p>Ein bekanntes Modell zur konstruktiven Konfliktlösung ist die <strong>Gewaltfreie Kommunikation</strong> (Beobachtung -> Gefühl -> Bedürfnis -> Bitte).</p>
        <p>Bringt die folgenden Sätze in die richtige zeitliche Reihenfolge (Stufe 1 bis 4). Welcher Buchstabe ist Stufe 1, welcher Stufe 2 usw.?</p>
        
        <div class="snippet-box" id="p4-dynamic-content"></div>

        <div style="text-align: center; margin-top: 20px;">
            <p>Tragt die 4 Buchstaben in der richtigen Reihenfolge ein (Beobachtung -> Gefühl -> Bedürfnis -> Bitte):</p>
            <input type="text" id="input-p4" class="puzzle-input" placeholder="4 Buchstaben">
            <br>
            <button class="btn" onclick="checkPuzzle4()">Code prüfen</button>
            <div id="feedback-p4" class="feedback"></div>
        </div>

        <div class="flex-buttons">
            <button class="btn" style="background-color: #64748b;" onclick="backToDashboard()">Zurück zum Dashboard</button>
        </div>
        <div class="copyright">CC By Frank Pradel</div>
    </div>

    <div id="screen-win" class="screen">
        <h2 style="color: #10b981; text-align: center;">🎉 Glückwunsch! Gruppen-Safe geöffnet! 🎉</h2>
        <p>Eure Gruppe hat bewiesen, dass sie die literarischen und journalistischen Hürden meistern kann! Eure Codes waren fehlerfrei.</p>
        
        <div class="master-lock-section" style="border: 3px solid #10b981; background-color: #064e3b; margin: 25px 0;">
            <h3 style="color: #4ade80; margin-top: 0; text-transform: uppercase;">🔒 Euer Beitrag für das Klassen-Geheimnis 🔒</h3>
            <p>Die Schatztruhe ist mit **zwei vierstelligen Schlössern** gesichert (ein linkes und ein rechtes Schloss). Jede Gruppe besitzt genau ein Puzzleteil. Tragt euren Hinweis jetzt in der Klasse vor:</p>
            
            <div class="analog-code-box" id="final-clue-display"></div>
            
            <p style="font-size: 10pt; color: #94a3b8; margin-top: 15px; margin-bottom: 0;">(Hinweis: Wartet, bis alle Gruppen fertig sind, und ordnet die Zahlen gemeinsam den beiden Schlössern zu!)</p>
        </div>

        <p style="text-align: center;">Eure Restzeit: <span id="finalTime" style="font-weight: bold; color: #38bdf8;"></span></p>
        <div class="copyright">CC By Frank Pradel</div>
    </div>
    
    <div id="screen-lose" class="screen">
        <h2 style="color: #ef4444; text-align: center;">❌ Die Zeit ist abgelaufen! ❌</h2>
        <p>Die Sonderausgabe konnte nicht rechtzeitig übermittelt werden. Analysiert im Team eure Fehler und startet einen neuen Versuch.</p>
        <div style="text-align: center; margin-top: 20px;">
            <button class="btn" onclick="location.reload()">Erneut versuchen</button>
        </div>
        <div class="copyright">CC By Frank Pradel</div>
    </div>
</div>

<script>
    const gameData = {json_str};
    let currentGroup = null;
    let timer;
    let totalSeconds = 70 * 60; // 70 Minuten
    let solvedPuzzles = {{ 1: false, 2: false, 3: false, 4: false }};

    function confirmGroup() {{
        currentGroup = document.getElementById('group-dropdown').value;
        document.getElementById('screen-group-select').classList.remove('active');
        document.getElementById('screen-intro').classList.add('active');
        document.getElementById('group-display-name').innerText = "Angemeldet als: GRUPPE " + currentGroup;
        
        renderDynamicContent();
    }}

    function renderDynamicContent() {{
        let data = gameData[currentGroup];

        // Render P1
        let p1Html = "";
        data.p1.items.forEach((item, index) => {{
            let optsHtml = '<option value="">-- Bitte wählen --</option>';
            item.opts.forEach(opt => {{
                optsHtml += `<option value="${{opt[0]}}">${{opt[1]}}</option>`;
            }});
            p1Html += `
            <div class="snippet-box">
                <strong>${{item.label}}</strong> ${{item.q}}
                <select id="p1-s${{index}}">${{optsHtml}}</select>
            </div>`;
        }});
        document.getElementById('p1-dynamic-content').innerHTML = p1Html;

        // Render P2
        let p2Html = "";
        data.p2.items.forEach((item, index) => {{
            let optsHtml = '<option value="">-- Bitte wählen --</option>';
            item.opts.forEach(opt => {{
                optsHtml += `<option value="${{opt[0]}}">${{opt[1]}}</option>`;
            }});
            p2Html += `
            <div class="snippet-box">
                <strong>${{item.label}}</strong> ${{item.q}}
                <select id="p2-s${{index}}">${{optsHtml}}</select>
            </div>`;
        }});
        document.getElementById('p2-dynamic-content').innerHTML = p2Html;

        // Render P3
        let p3Html = "";
        const p3Labels = ["A", "B", "C", "D", "E", "F"];
        data.p3.texts.forEach((item, index) => {{
            let optsHtml = '<option value="">-- Textform --</option>';
            data.p3.opts.forEach(opt => {{
                optsHtml += `<option value="${{opt[0]}}">${{opt[1]}}</option>`;
            }});
            p3Html += `
            <div class="snippet-box">
                <strong>Text ${{p3Labels[index]}}:</strong> ${{item.text}}<br>
                <select id="p3-s${{index}}" style="margin-top: 10px;">${{optsHtml}}</select>
            </div>`;
        }});
        document.getElementById('p3-dynamic-content').innerHTML = p3Html;

        // Render P4
        let p4Html = "<ul>";
        const p4Labels = ["A", "B", "C", "D"];
        data.p4.sentences.forEach((item, index) => {{
            p4Html += `<li><strong>Satz ${{p4Labels[index]}}:</strong> "${{item.text}}"</li>`;
        }});
        p4Html += "</ul>";
        document.getElementById('p4-dynamic-content').innerHTML = p4Html;
    }}

    function startGame() {{
        document.getElementById('screen-intro').classList.remove('active');
        document.getElementById('screen-dashboard').classList.add('active');
        document.getElementById('timerDisplay').style.display = 'inline-block';
        startTimer();
    }}

    function startTimer() {{
        timer = setInterval(function() {{
            if (totalSeconds <= 0) {{
                clearInterval(timer);
                showScreen('screen-lose');
            }} else {{
                totalSeconds--;
                let mins = Math.floor(totalSeconds / 60);
                let secs = totalSeconds % 60;
                document.getElementById('timerDisplay').innerText = 
                    (mins < 10 ? "0" + mins : mins) + ":" + (secs < 10 ? "0" + secs : secs);
            }}
        }}, 1000);
    }}

    function showScreen(screenId) {{
        document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
        document.getElementById(screenId).classList.add('active');
    }}

    function openPuzzle(num) {{ showScreen('screen-puzzle-' + num); }}
    function backToDashboard() {{ showScreen('screen-dashboard'); }}

    function checkPuzzle1() {{
        let val = document.getElementById('input-p1').value.trim().toUpperCase();
        let fb = document.getElementById('feedback-p1');
        if (val === gameData[currentGroup].p1.code) {{
            fb.className = "feedback success";
            fb.innerText = "Korrekt! Baustein 1: " + val;
            markSolved(1);
        }} else {{
            fb.className = "feedback error";
            fb.innerText = "Falscher Code. Prüft eure Antworten genau.";
        }}
    }}

    function checkPuzzle2() {{
        let val = document.getElementById('input-p2').value.trim().toUpperCase();
        let fb = document.getElementById('feedback-p2');
        if (val === gameData[currentGroup].p2.code) {{
            fb.className = "feedback success";
            fb.innerText = "Korrekt! Baustein 2: " + val;
            markSolved(2);
        }} else {{
            fb.className = "feedback error";
            fb.innerText = "Falsch. Lest die Charakterbeschreibungen noch einmal im Detail.";
        }}
    }}

    function checkPuzzle3() {{
        let val = document.getElementById('input-p3').value.trim().toUpperCase();
        let fb = document.getElementById('feedback-p3');
        if (val === gameData[currentGroup].p3.code) {{
            fb.className = "feedback success";
            fb.innerText = "Korrekt! Baustein 3: " + val;
            markSolved(3);
        }} else {{
            fb.className = "feedback error";
            fb.innerText = "Leider falsch. Achtet auf die feinen Unterschiede der Textformen.";
        }}
    }}

    function checkPuzzle4() {{
        let val = document.getElementById('input-p4').value.trim().toUpperCase();
        let fb = document.getElementById('feedback-p4');
        if (val === gameData[currentGroup].p4.code) {{
            fb.className = "feedback success";
            fb.innerText = "Korrekt! Baustein 4: " + val;
            markSolved(4);
        }} else {{
            fb.className = "feedback error";
            fb.innerText = "Nicht ganz. Erinnert euch an die Struktur: Beobachtung -> Gefühl -> Bedürfnis -> Bitte.";
        }}
    }}

    function markSolved(num) {{
        solvedPuzzles[num] = true;
        document.getElementById('badge-' + num).className = "status-badge status-solved";
        document.getElementById('badge-' + num).innerText = "Gelöst";
        document.getElementById('card-' + num).classList.add('solved');
    }}

    function checkMasterCode() {{
        let val = document.getElementById('masterInput').value.trim().toUpperCase();
        let fb = document.getElementById('masterFeedback');
        
        if (val === gameData[currentGroup].master) {{
            clearInterval(timer);
            let mins = Math.floor(totalSeconds / 60);
            let secs = totalSeconds % 60;
            document.getElementById('finalTime').innerText = mins + " Minuten und " + secs + " Sekunden";
            document.getElementById('final-clue-display').innerText = gameData[currentGroup].clue;
            showScreen('screen-win');
        }} else {{
            fb.className = "feedback error";
            fb.innerText = "Der Master-Code ist inkorrekt. Format beachten: CODE1-CODE2-CODE3-CODE4";
        }}
    }}
</script>

</body>
</html>
"""

file_name = "literatur_escape_game_v6.html"
with open(file_name, "w", encoding="utf-8") as f:
    f.write(html_content)



Das Escape Game ist nun für **zwei vierstellige Zahlenschlösser** (also genau 8 Ziffern für 8 Gruppen) konfiguriert!

Deine fertige Datei ist hier abrufbar:


**So funktioniert die neue Verteilung in der Klasse:**

* Wenn eine Gruppe im Spiel ihren eigenen, einzigartigen Mastercode knackt, erhält sie genau *einen* Hinweis für die analogen Schlösser.
* Die Hinweise sind jetzt wie folgt aufgebaut:
* **Gruppe 1 bis 4** knacken das **LINKE Schloss**. (Die Kombination lautet: **8 - 4 - 1 - 3**)
* Gruppe 1 erhält: "1. Stelle: 8"
* Gruppe 2 erhält: "2. Stelle: 4" ... usw.


* **Gruppe 5 bis 8** knacken das **RECHTE Schloss**. (Die Kombination lautet: **6 - 2 - 7 - 5**)
* Gruppe 5 erhält: "1. Stelle: 6"
* Gruppe 6 erhält: "2. Stelle: 2" ... usw.





**Für dich als Lehrkraft bedeutet das:** Du musst vor der Stunde lediglich das linke Zahlenschloss auf `8-4-1-3` und das rechte Zahlenschloss auf `6-2-7-5` einstellen. Die Anleitung im Spiel ("Intro Screen" und "Win Screen") weist die 8 Gruppen klar darauf hin, dass sie nach erfolgreichem Abschluss gemeinsam zusammenkommen müssen, um ihre individuellen Ziffern an den beiden Schlössern zu kombinieren.

Viel Spaß bei dieser kooperativen Schatzsuche! Lass mich wissen, falls du die analogen Codes noch auf andere Zahlen ändern möchtest.