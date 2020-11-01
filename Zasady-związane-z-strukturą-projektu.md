# Ogólne

1. starajmy się rozmieszczać pliki **domenowo**. [Zobacz tu](https://medium.com/@hassan.djirdeh/domain-driven-react-redux-a474ecf7d126)
2. Nazwy funkcji/metod powinny być zapisane camelcase i zawierać czasownik (co sugeruje że coś robią) np. isEmail, getUsers, sendEmailToAdmin
3. Nazwy klas powinny zaczynać się dużą literom np. class Users. ale instancji stworzonej na podstawie klasy małą np. const instancja = new Users();
4. Stosujemy typ wyliczeniowy (enum) gdy jakaś zmienna przyjmuje tylko znaną nam skończoną ilość wartości. Nie próbujmy zastępować go js Object.
5. Starajmy się stosować SOLID 
* dana klasa powinna mieć jeden główny cel/odpowiedzialność
* kod powinien być możliwy do rozszerzania i zamknięty na modyfikacje. upraszając: wszystkie wartości i metody klasy powinny być na start protected, gdy chcemy je udostępniać klasom 3 public a gdy z jakiegoś powodu nie chcemy by można było je rozszerzać private  
(zachęcam do poznania się ze wszystkimi zasadami)

6. Wartość w enum Zapisujemy dużymi lierami 
`
enum Color {  
BLACK = "black",   
RED = "red"  
}
`
7. lerna add nazwa_biblioteki --scope=@project/nazwa_czesci_projektu np. lerna add yup --scope=@project/frontend  (nie używamy npm install) 

## Front
1. Nazwy plików ts i tsx zawsze dużymi literami. np. User.ts , UserTooltip.tsx. Rozszerzenie tsx mają mieć tylko pliki w których używamy JSX. 
2. W pliku to co eksportujemy ma mieć zawsze nazwę nie robimy tak:  
`export default {
  medium: "16px",
  desktopSmall: "16px",
  desktopMedium: "24px"
}`
3. Nie betonujemy css. tzn. Jeśli jakiejś właściwości nie chcesz ustawiać lub jej wartość nie jest dla nas istotna to zostawmy nie ustawioną. np. body ma ustawiony font-size i chcemy tą właściwość zmienić w jakimś potomku  
**Zle**:  
`font: italic bold 12px/30px Georgia, serif;`  
**Dobrze**:  
`font-size:12px`
4. Wartości stałe w css np. rozmiar fonta, kolor powinny być nazywane na podstawie tego czym są a nie do czego zostaną użyte np.  
**Zle**:  
`enum Color {starBackground='#ff0000'}`  
**Dobrze**:  
`enum Color {RED='#ff0000'}`  
**Skrajnie źle**:  
`const Btn = styled.button'
color:${Color.starBackground}
'`
5. Obrazki do projektu umieszczamy w katalogu public

## Mobile
1. Nazwy plików ts i tsx zawsze dużymi literami. np. User.ts , UserTooltip.tsx. Rozszerzenie tsx mają mieć tylko pliki w których używamy JSX. 
2. W pliku to co eksportujemy ma mieć zawsze nazwę nie robimy tak:  
`export default {
  medium: "16px",
  desktopSmall: "16px",
  desktopMedium: "24px"
}`
3. Nie betonujemy css. tzn. Jeśli jakiejś właściwości nie chcesz ustawiać lub jej wartość nie jest dla nas istotna to zostawmy nie ustawioną. np. body ma ustawiony font-size i chcemy tą właściwość zmienić w jakimś potomku  
**Zle**:  
`font: italic bold 12px/30px Georgia, serif;`  
**Dobrze**:  
`font-size:12px`
4. Wartości stałe w css np. rozmiar fonta, kolor powinny być nazywane na podstawie tego czym są a nie do czego zostaną użyte np.  
**Zle**:  
`enum Color {starBackground='#ff0000'}`  
**Dobrze**:  
`enum Color {RED='#ff0000'}`  
**Skrajnie źle**:  
`const Btn = styled.button'
color:${Color.starBackground}
'`
5. Obrazki do projektu umieszczamy w katalogu android/app/src/main/res/drawable 
W pliku odwołujemy się w ten sposób do obrazów  <Search source={{uri:'ic_search'}}/>
Nie podajemy importa, ani nic innego dlatego, że w ten sposób po dodaniu do Xcoda obrazków od razu będą działać w projekcie. 
6. Jeżeli tworzymy style dla Text to tworzymy go w ten sposób:
**Dobrze**:  
`export const FilterList = styled(MyText)({
    fontSize: FontSize.NORMAL,
    fontWeight: FontWeight.BOLD,
    color: Color.DARKGREY,
})`

MyText- to globalny styl, zawierający fontFamily: Montserrat i tylko tego fontu należy używać w projekcie.

6. Gdy dodajemy cienie do klasy robimy to w następujący sposób:
**Dobrze**:  
`...getShadowStyle(5, Color.LIGHTGREYX,1),`
Używamy do tego klasy getShadowStyle

7. Nawigacja:
 - dodając nowy ekran, który ma zawierać dolną nawigacje, a który ma nie występować na dolnym pasku robimy to w następujący sposób, pomijając 
 dodanie do tablicy IconsMenu dodanie ikonki. Dodajemy go do TabNavigation.
**Dobrze**:  
`  <Tab.Screen name={NavigationName.SINGLEMOVIE} component={SingleMovie} />`
- dodając nowy ekran, który ma nie zawierać dolnej nawigacji umieszczamy go w AuthorizationNavigation.