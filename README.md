# Osobni stranka Vojtech Huml

Jednoducha osobni webova stranka vytvorena v HTML a CSS se zamerenim na pristupnost WCAG 2.2 AA a media rules

Nasazena verze https://v-humll.github.io/osobni-stranka/

## Media rules

| Pravidlo | Co se meni a proc |
| --- | --- |
| min-width 40em 60em 80em | Navigace se na sirsi obrazovce srovna do radku a karty projektu se rozlozi do dvou a tri sloupcu aby byl obsah prehledny bez vodorovneho posuvniku |
| prefers-color-scheme dark | Prepne barvy pozadi textu a odkazu na tmave schema a nastavi tmave posuvniky pro pohodlne cteni v tmavem prostredi |
| prefers-contrast more | Zvysi kontrast textu a odkazu na uroven AAA zesili okraje a podtrhne odkazy aby byl text lepe citelny |
| prefers-color-scheme dark and prefers-contrast more | Spoji tmave pozadi s nejvyssim kontrastem bileho textu a svetlych odkazu kdyz ma uzivatel zapnute obe volby |
| prefers-reduced-motion reduce | Vypne plynule rolovani a zrusi animace i prechody aby pohyb na strance nezpusoboval obtize |
| prefers-reduced-transparency reduce | Nahradi polopruhledne pozadi karet a rozostreni plnou barvou aby byl text vzdy dobre citelny |
| forced-colors active | Nastavi viditelne okraje prvku barvu odkazu a zvyrazneni fokusu pomoci systemovych barev |
