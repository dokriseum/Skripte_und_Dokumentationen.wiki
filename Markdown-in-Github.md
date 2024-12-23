# Wie kann man in Github-Wiki Texte in Markdown formatieren?

<html><head></head><body><p>Markdown ist die Sprache, die GitHub-Wikis verwenden, um Inhalte zu formatieren. Hier ist ein Überblick über die grundlegende Syntax und Formatierungsmöglichkeiten, die du in einem GitHub-Wiki verwenden kannst:</p>
<hr>
<h3><strong>1. Überschriften</strong></h3>
<pre><code class="language-markdown"># H1
## H2
### H3
#### H4
##### H5
###### H6
</code></pre>
<p><strong>Ergebnis:</strong></p>

```HTML
<h1>H1</h1>
<h2>H2</h2>
<h3>H3</h3>
<h4>H4</h4>
<h5>H5</h5>
<h6>H6</h6>
```

<hr>
<h3><strong>2. Textformatierung</strong></h3>
<ul>
<li><strong>Fett:</strong> <code>**Text**</code> oder <code>__Text__</code> → <strong>Text</strong></li>
<li><em>Kursiv:</em> <code>*Text*</code> oder <code>_Text_</code> → <em>Text</em></li>
<li><em><strong>Fett und Kursiv:</strong></em> <code>***Text***</code> → <em><strong>Text</strong></em></li>
<li><del>Durchgestrichen:</del> <code>~~Text~~</code> → <del>Text</del></li>
</ul>
<hr>
<h3><strong>3. Listen</strong></h3>
<ul>
<li>
<p><strong>Ungeordnete Liste:</strong></p>
<pre><code class="language-markdown">- Element 1
- Element 2
  - Unterelement
</code></pre>
<p><strong>Ergebnis:</strong></p>
<ul>
<li>Element 1</li>
<li>Element 2
<ul>
<li>Unterelement</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Geordnete Liste:</strong></p>
<pre><code class="language-markdown">1. Element 1
2. Element 2
</code></pre>
<p><strong>Ergebnis:</strong></p>
<ol>
<li>Element 1</li>
<li>Element 2</li>
</ol>
</li>
</ul>
<hr>
<h3><strong>4. Links</strong></h3>
<pre><code class="language-markdown">[Link-Text](URL)
</code></pre>
<p><strong>Beispiel:</strong></p>
<pre><code class="language-markdown">[GitHub](https://github.com)
</code></pre>
<p><strong>Ergebnis:</strong> <a href="https://github.com">GitHub</a></p>
<hr>
<h3><strong>5. Bilder</strong></h3>
<pre><code class="language-markdown">![Alt-Text](URL)
</code></pre>
<p><strong>Beispiel:</strong></p>
<pre><code class="language-markdown">![GitHub-Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
</code></pre>
<p><strong>Ergebnis:</strong><br>
<img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" alt="GitHub-Logo"></p>
<hr>
<h3><strong>6. Zitate</strong></h3>
<pre><code class="language-markdown">&gt; Dies ist ein Zitat.
&gt;&gt; Verschachteltes Zitat.
</code></pre>
<p><strong>Ergebnis:</strong></p>
<blockquote>
<p>Dies ist ein Zitat.</p>
<blockquote>
<p>Verschachteltes Zitat.</p>
</blockquote>
</blockquote>
<hr>
<h3><strong>7. Code</strong></h3>
<ul>
<li><strong>Inline-Code:</strong> <code>`Code`</code></li>
<li><strong>Codeblöcke:</strong>
<pre><code class="language-markdown">```Sprache
Code
</code></pre>
<pre><code></code></pre>
</li>
</ul>
<p><strong>Beispiel:</strong></p>
<pre><code class="language-markdown">```python
def hello_world():
    print("Hello, World!")
</code></pre>
<pre><code>**Ergebnis:**
```python
def hello_world():
    print("Hello, World!")
</code></pre>
<hr>
<h3><strong>8. Tabellen</strong></h3>
<pre><code class="language-markdown">| Spalte 1 | Spalte 2 | Spalte 3 |
|----------|----------|----------|
| Wert 1   | Wert 2   | Wert 3   |
| Wert A   | Wert B   | Wert C   |
</code></pre>
<p><strong>Ergebnis:</strong></p>

Spalte 1 | Spalte 2 | Spalte 3
-- | -- | --
Wert 1 | Wert 2 | Wert 3
Wert A | Wert B | Wert C


<hr>
<h3><strong>9. Horizontale Linie</strong></h3>
<pre><code class="language-markdown">---
</code></pre>
<h2><strong>Ergebnis:</strong></h2>
<hr>
<h3><strong>10. Checkboxen</strong></h3>
<pre><code class="language-markdown">- [ ] Aufgabe 1
- [x] Aufgabe 2
</code></pre>
<p><strong>Ergebnis:</strong></p>
<ul class="contains-task-list">
<li class="task-list-item"><input type="checkbox" disabled="disabled"> Aufgabe 1</li>
<li class="task-list-item"><input type="checkbox" checked="checked" disabled="disabled"> Aufgabe 2</li>
</ul>
<hr>
<h3><strong>11. Emojis</strong></h3>
<pre><code class="language-markdown">:smile:
</code></pre>
<p><strong>Ergebnis:</strong> 😄</p>
<hr>
<p>Mit dieser Syntax kannst du deine GitHub-Wiki-Seiten übersichtlich und professionell gestalten. 🎉</p></body></html>Markdown ist die Sprache, die GitHub-Wikis verwenden, um Inhalte zu formatieren. Hier ist ein Überblick über die grundlegende Syntax und Formatierungsmöglichkeiten, die du in einem GitHub-Wiki verwenden kannst:

---

### **1. Überschriften**
```markdown
# H1
## H2
### H3
#### H4
##### H5
###### H6
```

**Ergebnis:**

# H1
## H2
### H3
#### H4
##### H5
###### H6

---

### **2. Textformatierung**
- **Fett:** `**Text**` oder `__Text__` → **Text**
- *Kursiv:* `*Text*` oder `_Text_` → *Text*
- ***Fett und Kursiv:*** `***Text***` → ***Text***
- ~~Durchgestrichen:~~ `~~Text~~` → ~~Text~~

---

### **3. Listen**
- **Ungeordnete Liste:**
  ```markdown
  - Element 1
  - Element 2
    - Unterelement
  ```
  **Ergebnis:**
  - Element 1
  - Element 2
    - Unterelement

- **Geordnete Liste:**
  ```markdown
  1. Element 1
  2. Element 2
  ```
  **Ergebnis:**
  1. Element 1
  2. Element 2

---

### **4. Links**
```markdown
[Link-Text](URL)
```
**Beispiel:**
```markdown
[[GitHub](https://github.com/)](https://github.com)
```
**Ergebnis:** [GitHub](https://github.com)

---

### **5. Bilder**
```markdown
![Alt-Text](URL)
```
**Beispiel:**
```markdown
![GitHub-Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
```
**Ergebnis:**  
![GitHub-Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

---

### **6. Zitate**
```markdown
> Dies ist ein Zitat.
>> Verschachteltes Zitat.
```
**Ergebnis:**

> Dies ist ein Zitat.
>> Verschachteltes Zitat.

---

### **7. Code**
- **Inline-Code:** `` `Code` ``
- **Codeblöcke:**
  ```markdown
  ```Sprache
  Code
  ```
  ```
**Beispiel:**
```markdown
```python
def hello_world():
    print("Hello, World!")
```
```
**Ergebnis:**
```python
def hello_world():
    print("Hello, World!")
```

---

### **8. Tabellen**
```markdown
| Spalte 1 | Spalte 2 | Spalte 3 |
|----------|----------|----------|
| Wert 1   | Wert 2   | Wert 3   |
| Wert A   | Wert B   | Wert C   |
```
**Ergebnis:**

| Spalte 1 | Spalte 2 | Spalte 3 |
|----------|----------|----------|
| Wert 1   | Wert 2   | Wert 3   |
| Wert A   | Wert B   | Wert C   |

---

### **9. Horizontale Linie**
```markdown
---
```

**Ergebnis:**
---

---

### **10. Checkboxen**
```markdown
- [ ] Aufgabe 1
- [x] Aufgabe 2
```
**Ergebnis:**
- [ ] Aufgabe 1
- [x] Aufgabe 2

---

### **11. Emojis**
```markdown
:smile:
```
**Ergebnis:** 😄

---

Mit dieser Syntax kannst du deine GitHub-Wiki-Seiten übersichtlich und professionell gestalten. 🎉




# Kann man auch Texte verstecken bzw. ausklappbar machen?

Ja, du kannst ausklappbare Abschnitte (sogenannte "Details" oder "Disclosure Widgets") in Markdown erstellen, indem du die HTML-Tags `<details>` und `<summary>` verwendest. GitHub unterstützt diese HTML-Tags direkt in Markdown-Dokumenten, einschließlich GitHub-Wikis.

### **Syntax für ausklappbaren Text**
```markdown
<details>
  <summary>Ausklappbarer Text</summary>

  Dies ist der versteckte Inhalt. Du kannst hier beliebigen Text, Listen oder sogar Bilder einfügen.

  - Punkt 1
  - Punkt 2

  ![Beispielbild](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
</details>
```

### **Ergebnis:**
<details>
  <summary>Ausklappbarer Text</summary>

  Dies ist der versteckte Inhalt. Du kannst hier beliebigen Text, Listen oder sogar Bilder einfügen.

  - Punkt 1
  - Punkt 2

  ![Beispielbild](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
</details>

---

### **Einsatzmöglichkeiten:**
1. **FAQ-Bereich:** Verstecke Antworten, die bei Bedarf ausklappbar sind.
2. **Technische Details:** Verstecke Codebeispiele oder umfangreiche technische Anweisungen.
3. **Lange Inhalte:** Verstecke Abschnitte, um die Übersichtlichkeit zu erhöhen.

### **Hinweise:**
- Der Text innerhalb von `<summary>` wird immer sichtbar angezeigt und dient als „Titel“ für den ausklappbaren Bereich.
- Der Inhalt innerhalb des `<details>`-Tags ist standardmäßig versteckt und wird durch Klicken auf den Titel angezeigt.
- Du kannst auch verschachtelte `<details>`-Tags verwenden, um mehrstufige ausklappbare Abschnitte zu erstellen.

Diese Funktion ist ideal, um die Lesbarkeit deiner Wiki-Seiten zu verbessern und Inhalte bei Bedarf ein- oder auszublenden! 🎉