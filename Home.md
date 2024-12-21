# VIM Modes

## Main Modes

- Normal Mode <br>
- Insert Mode <br>
- Line Mode <br>
<br>
# VIM Commands

w - small - save <br>
q - small - quit <br>
<br>
## VIM Commands helper
! 

## Navigation Commands
H - Left <br>
J - Down <br>
K - Up <br>
L - Right <br>
ctrl+f  move forward <br>
ctrl+b move backward page <br>

w - ein Wort weiter und cursor am Anfang des Wortes <br>
W nächster Buchstabe nach Whitespace <br>
e - ein Wort weiter aber cursor am Ende des Wortes <br>
E - ein Wort weiter Trennung bei Whitespace aber am Ende <br>
b - ein Wort zurück <br>
B - Ein Wort zurück <br>
1gg - beginning of the file <br>
$G - last line <br>

5gg - um in Zeile 5 zu springen <br>
5G - um in Zeile 5 zu springen <br>
0 - am Anfang Zeile <br>
$ - am Ende der Zeile <br>
^- erster Character <br>
:100 um in Zeile 100 über line mode zu springen <br>
ctrl+g welche Zeile + Cursor Postion + Max Zeilen ausgabe <br>
g+ctrl+g gibt Informationen über Character Count und Word count

# Vim Configuration

set number "Show Linenumer <br>
set relativenumber "Show Numers relativ to cursor <br>
set number relativenumber "hybrid mode both relativ number and linenumber are shown <br>
set ruler "Lineal ist um Unten zu zeigen in bei welchem Wort man ist <br>
set xyz! "das Ausrufezeichen ist für toogle on off <br>

# Eclipse
hybrid und relative numbers link: https://codeyarns.wordpress.com/2015/05/21/how-to-get-relative-line-numbers-in-eclipse/ <br>

## VIM Deleting
wenn ein Text gelöscht wird, wird er eigentlich ausgeschnitten und ist im "Default" Register <br>
gespeichert.

x - auf dem Cursor löschen <br>
X - vor dem Cursor löschen <br>

D - Deletionmode hier kann man alle navigationcommands benutzen um damit auch zu löschen. Beispiele: <br>
dw - delete word.  "d" steht scheinbar generel für deletemode <br>
dj,dk,dl,dh um in die entsprechende Richtung zu löschen <br>
d0 um vom Anfang bis zur aktuellen Cursor Position alles zu löschen <br>

dt - delete until Beispiel dtw löscht alles bis zum nächsten w <br>

## Cutting, Copy Paste

p - fügt auf dem Cursor ein <br>
P - für vor dem Cursor ein <br>
2p - um den Text 2 mal einzufügen <br>


Löschen ist immer! cut delete = cut <br>
kopieren ist in vim yenk, also y <br>
paste ist put <br>
<br>
y ist kopieren, also kann man auch yw für word kopieren benutzen. <br>
yy ist kopieren der aktuellen Zeile <br>
4yy um mehrere Zeilen zu kopieren<br>
u um etwas Rückgängig zu machen <br>
ctrl+r ist redo <br>
<br>
# Register Types
unnamed ""  holds text from d,c,s,x and y operations <br>
number  "0" "1" bis 9  <br>
alphabetical "a-z <br>
black hole register "_ <br>
### numbered
- 0 holds always the last text yanked, so only copied. Delete moves will be stored by default
in the unnamend register<br>
- 1 holds the last text d(delete) or c(changed)
mit jeden delete oder change ändern sie sich <br>
named <br>
<br>
:reg " um Register anzeigen zu lassen <br>
:reg a - um den Inhalt von Register a anzeigen zu lassen <br>
### alphabetical
storing - is stored for register a with "a and then yy for example.
appending - is append by using the kapital letter so for register "a it would be "A
we can use the full alphabet for named register <br>


## Help
:help <br>

# Inserting

I - bei den ersten freien Character einsteigen und schreiben. Insert for the first none blank character <br>
a - nach der aktuellen Cursor position einsteigen zu schreiben.<br>
A - großes A am Ender der Zeile einsteigen <br>
o - new line under the current and start with insert mode <br>
O - new line upper the current and srart with insert mode <br>
Zahl eingeben 5, 6, 7 und dann i oder o oder O dann Text eingeben und ESC drücken. Hiernach wird das was eingeben wurde 5, 6 oder 7 mal wiederholt je nachdem welche Zahl man eingeben hat. <br>

# Replace Mode
R - großes R shift R - In Replacement Mode springen
hier ändert man dann den Text. Der Vorteil im Vergliech zum insert Mode ist das man aktiv überschreibt. Das kann man z.b gut für Kommentare nutzen weil sich die Zeilenlänge nicht ändert <br>

# Change Mode
cw - das aktuelle Wort wird gelöscht und man steigt im insert modus ein <br>

# Upper Lower Case
~ converts a character from lower to upper case <br>
g~ converts the whole line <br>
gUw - Word uppercase <br>
gU kann genutzt werden für uppercase Methodiken <br>

# Visual Mode

v - enter visual mode <br>
U - im visual mode kann es genutzt werden um character in lower oder upper case zu verwandeln<br>
vw + U um das word uppercase zu machen <br>

# Search
f - danach character den man sucht um zu den nächsten Wort zu springen mit diesem Character <br>
2f oder auch 5f ist ebenfalls möglich um zum 2ten oder 5ten auftreten des characters zu springen <br>
; - mit Semikolon kann ich die Suche wiederholen <br>
, - gehe ich rückwärts <br>
/ - und dann den Namen.  /and springt z.b zum nächsten auftreten von and <br>
n - wenn suche aktiv dann springe zum nächsten. <br>
N - suche zurückspringen mit großem N <br>


# Neovim - Plugins

Lazzy = plugin Manager https://github.com/folke/lazy.nvim

Render-Markdown.nvim https://github.com/MeanderingProgrammer/render-markdown.nvim

