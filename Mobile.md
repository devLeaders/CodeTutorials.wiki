1. Nazwy plików ts i tsx zawsze dużymi literami. np. User.ts , UserTooltip.tsx. Rozszerzenie tsx mają mieć tylko pliki w których używamy JSX.
2. W pliku to co eksportujemy ma mieć zawsze nazwę nie robimy tak:
export default { medium: "16px", desktopSmall: "16px", desktopMedium: "24px" }
3. Nie betonujemy css. tzn. Jeśli jakiejś właściwości nie chcesz ustawiać lub jej wartość nie jest dla nas istotna to zostawmy nie ustawioną. np. body ma ustawiony font-size i chcemy tą właściwość zmienić w jakimś potomku
Zle:
font: italic bold 12px/30px Georgia, serif;
Dobrze:
font-size:12px
4. Wartości stałe w css np. rozmiar fonta, kolor powinny być nazywane na podstawie tego czym są a nie do czego zostaną użyte np.
Zle:
enum Color {starBackground='#ff0000'}
Dobrze:
enum Color {RED='#ff0000'}
Skrajnie źle:
const Btn = styled.button' color:${Color.starBackground} '
5. Obrazki do projektu umieszczamy w katalogu android/app/src/main/res/drawable 
W pliku odwołujemy się w ten sposób do obrazów  <Search source={{uri:'ic_search'}}/>
Nie podajemy importa, ani nic innego dlatego, że w ten sposób po dodaniu do Xcoda obrazków od razu będą działać w projekcie. 
6. Przed zrobieniem push na mastera usuń wszystkie consol.log 