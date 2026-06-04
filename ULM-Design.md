<html><head></head><body><h1>UML Designer Preview</h1><p>A simple web-based UML designer and preview tool using <strong>Tailwind CSS</strong>, <strong>jQuery</strong>, <strong>Mermaid.js</strong>, <strong>CodeMirror</strong>, <strong>Panzoom</strong>, and <strong>jsPDF</strong>.</p><p>This tool allows users to write UML diagram code, preview it instantly, zoom the diagram, move the diagram, and download it as <strong>PNG</strong>, <strong>JPG</strong>, <strong>PDF</strong>, or <strong>SVG</strong>.</p><hr><h2>Features</h2><ul><li><p>Write UML using Mermaid syntax</p></li><li><p>Live UML preview</p></li><li><p>Support Class Diagram</p></li><li><p>Support Sequence Diagram</p></li><li><p>Support Flowchart Diagram</p></li><li><p>Code editor with line numbers</p></li><li><p>Auto render after typing</p></li><li><p>Manual render button</p></li><li><p>Click preview to open full image preview</p></li><li><p>Zoom in / zoom out diagram</p></li><li><p>Drag and move diagram</p></li><li><p>Reset zoom</p></li><li><p>Download diagram as:</p><ul><li><p>PNG</p></li><li><p>JPG</p></li><li><p>PDF</p></li><li><p>SVG</p></li></ul></li><li><p>Fully frontend only</p></li><li><p>No backend required</p></li></ul><hr><h2>Technologies Used</h2>
Technology | Usage
-- | --
HTML | Main webpage structure
Tailwind CSS | UI design and responsive layout
jQuery | Button click events and DOM handling
Mermaid.js | UML diagram rendering
CodeMirror | Code editor
Panzoom | Zoom and drag preview
jsPDF | Export diagram to PDF

<hr><h2>Download Diagram</h2><p>You can download the rendered UML diagram.</p><p>Supported formats:</p><pre><code class="language-text">PNG
JPG
PDF
SVG
</code></pre><h3>How to Download</h3><ol><li><p>Select file type from dropdown</p></li><li><p>Click <strong>Download</strong></p></li><li><p>File will be downloaded automatically</p></li></ol><p>Example output files:</p><pre><code class="language-text">uml-diagram.png
uml-diagram.jpg
uml-diagram.pdf
uml-diagram.svg
</code></pre><hr><h2>Supported Mermaid Diagram Types</h2><p>This project supports all diagram types supported by Mermaid.js.</p><p>Common examples:</p><pre><code class="language-text">classDiagram
sequenceDiagram
flowchart
stateDiagram
erDiagram
journey
gantt
pie
mindmap
timeline
</code></pre><hr><h2>Class Diagram Example</h2><pre><code class="language-mermaid">classDiagram
class User {
  +int id
  +string name
  +string email
  +login()
  +logout()
}

class Product {
  +int id
  +string title
  +double price
}

class Order {
  +int id
  +double total
  +createOrder()
}

User "1" --&gt; "many" Order
Order "many" --&gt; "many" Product
</code></pre><hr><h2>Sequence Diagram Example</h2><pre><code class="language-mermaid">sequenceDiagram
actor User
participant App
participant API
participant Database

User-&gt;&gt;App: Click Login
App-&gt;&gt;API: POST /login
API-&gt;&gt;Database: Check user
Database--&gt;&gt;API: User found
API--&gt;&gt;App: Return token
App--&gt;&gt;User: Show dashboard
</code></pre><hr><h2>Flowchart Example</h2><pre><code class="language-mermaid">flowchart TD
A[Start] --&gt; B{User Login?}
B -- Yes --&gt; C[Show Dashboard]
B -- No --&gt; D[Show Login Page]
D --&gt; E[Submit Email and Password]
E --&gt; F{Valid?}
F -- Yes --&gt; C
F -- No --&gt; G[Show Error]
G --&gt; D
</code></pre><hr><h2>State Diagram Example</h2><pre><code class="language-mermaid">stateDiagram-v2
[*] --&gt; Idle
Idle --&gt; Loading
Loading --&gt; Success
Loading --&gt; Error
Success --&gt; [*]
Error --&gt; Idle
</code></pre><hr><h2>ER Diagram Example</h2><pre><code class="language-mermaid">erDiagram
USER ||--o{ ORDER : places
ORDER ||--|{ ORDER_ITEM : contains
PRODUCT ||--o{ ORDER_ITEM : includes

USER {
  int id
  string name
  string email
}

ORDER {
  int id
  double total
}

PRODUCT {
  int id
  string name
  double price
}
</code></pre><hr><h2>Main Functions</h2><h3><code inline="">renderUML()</code></h3><p>This function gets the UML code from CodeMirror editor and renders it using Mermaid.</p><pre><code class="language-javascript">async function renderUML() {
  const code = editor.getValue();
  const result = await mermaid.render(id, code);
  preview.html(result.svg);
}
</code></pre><hr><h3><code inline="">getSvgAsCanvas()</code></h3><p>This function converts the Mermaid SVG diagram to canvas.</p><p>It is used before downloading as:</p><pre><code class="language-text">PNG
JPG
PDF
</code></pre><hr><h3><code inline="">downloadImage(type)</code></h3><p>This function downloads the diagram as image.</p><p>Supported image types:</p><pre><code class="language-text">png
jpg
</code></pre><hr><h3><code inline="">downloadPDF()</code></h3><p>This function converts the diagram to image and adds it into PDF using jsPDF.</p><hr><h3><code inline="">openImagePreview()</code></h3><p>This function opens the diagram in a full preview modal.</p><p>It uses Panzoom to support:</p><pre><code class="language-text">Zoom
Move
Reset
</code></pre><hr><h2>Browser Support</h2><p>Recommended browsers:</p><pre><code class="language-text">Google Chrome
Microsoft Edge
Firefox
Safari
</code></pre><p>For best result, use Chrome or Edge.</p><hr><h2>Notes</h2><p>This project uses CDN libraries, so it needs internet connection.</p><p>If you want to use it offline, you need to download all libraries and link them locally.</p><hr><h2>Common Issues</h2><h3>Diagram does not show</h3><p>Check your Mermaid syntax.</p><p>Example valid syntax:</p><pre><code class="language-mermaid">flowchart TD
A[Start] --&gt; B[End]
</code></pre><hr><h3>Download PNG/JPG/PDF does not work</h3><p>Make sure the UML is rendered first.</p><p>Click:</p><pre><code class="language-text">Render
</code></pre><p>then try download again.</p><hr><h3>Zoom does not work</h3><p>Make sure Panzoom CDN is loaded correctly.</p><pre><code class="language-html">&lt;script src="https://cdn.jsdelivr.net/npm/@panzoom/panzoom@4.6.0/dist/panzoom.min.js"&gt;&lt;/script&gt;
</code></pre><hr><h3>PDF is too large</h3><p>Large UML diagrams will create large PDF size because the PDF uses image export.</p><p>To reduce size, use smaller diagrams or download as SVG.</p><hr><h2>Future Improvements</h2><p>Possible features to add later:</p><pre><code class="language-text">Save UML code to localStorage
Import UML code from file
Export UML code to .mmd file
Dark mode
Change Mermaid theme
Fullscreen editor
Multiple tabs for diagrams
Backend save history
Share diagram by link
</code></pre><hr><h2>License</h2><p>This project is free to use for learning and personal projects.</p><hr><h2>Author</h2><p>Created by Pheak Pheasa.</p></body></html>