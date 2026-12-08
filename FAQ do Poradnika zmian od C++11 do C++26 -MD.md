# Dodatek - FAQ

## `std::move` - czy można przenieść obiekt lokalny do globalnego?

Krótka odpowiedź: **tak, można przenieść obiekt lokalny do globalnego**, ale **tylko wtedy, gdy obiekt globalny potrafi przejąć zasób** (przez konstruktor przenoszący lub przenoszący operator przypisania).
Natomiast **nie można „przenieść życia” obiektu** — jego _czas życia_ pozostaje lokalny.

To jest kluczowa różnica.

***

### Co to znaczy w praktyce?

#### Można przenieść _zasoby_ obiektu lokalnego do globalnego

Przykład:

```cpp
#include <string>
#include <utility>

std::string globalnyNapis;

void funkcja()
{
    // Napis dłuższy niż bufor wewnętrzny (patrz uwaga niżej), więc dane leżą na stercie.
    std::string lokalnyNapis = "tekst na tyle długi, że trafia na stertę";

    // Zasób (bufor na stercie) przechodzi z lokalnyNapis do globalnyNapis.
    globalnyNapis = std::move(lokalnyNapis);
}
```

To działa, bo:

* `globalnyNapis` istnieje przez cały czas działania programu,
* `lokalnyNapis` istnieje tylko w `funkcja()`,
* ale **zasób** (bufor napisu) może zostać zabrany z `lokalnyNapis` i przekazany do `globalnyNapis`.

> **Uwaga:** większość implementacji `std::string` przechowuje bardzo krótkie napisy (np. do 15 znaków) wewnątrz samego obiektu, bez sterty (tzw. _small string optimization_). Dla takich napisów „przeniesienie" oznacza po prostu skopiowanie kilku bajtów. Poniższe rozważania dotyczą napisów, które trafiły na stertę.

***

#### Czego nie można zrobić?

Nie można „przenieść obiektu lokalnego tak, żeby stał się globalny".

To nie zadziała:

```cpp
#include <string>

std::string* globalnyWskaznik = nullptr;

void funkcja()
{
    std::string lokalnyNapis = "tekst";

    // BŁĄD LOGICZNY: wskaźnik globalny pokazuje na obiekt lokalny.
    globalnyWskaznik = &lokalnyNapis;
}   // lokalnyNapis jest tu niszczony — globalnyWskaznik wskazuje teraz na nieistniejący obiekt
```

`std::move` nie pomoże w tej sytuacji. Nie zmienia ono miejsca ani czasu życia obiektu, a referencji lub wskaźnika nie da się „przenieść" w to, co wskazują.

Dlaczego?

Bo **czas życia obiektu się nie zmienia**.
`lokalnyNapis` zostanie zniszczony po wyjściu z funkcji, więc globalny wskaźnik lub referencja byłyby „wiszące" (ang. _dangling_).

***

#### Najważniejsze zasady

* Można przenosić **zasoby** między obiektami o różnych czasach życia (np. lokalny → globalny, lokalny → statyczny, lokalny → element kontenera).
* Nie można przenosić **czasu życia** obiektu. Obiekt lokalny zawsze zostanie zniszczony po wyjściu z zakresu.
* Przenoszenie działa tylko wtedy, gdy obiekt docelowy ma konstruktor przenoszący lub przenoszący operator przypisania. Jeśli ich nie ma, zostanie użyte zwykłe kopiowanie.

***

#### Przykład poprawny i praktyczny

```cpp
#include <string>
#include <utility>

std::string globalnyNapis;

void inicjalizuj()
{
    std::string tymczasowy = "bardzo duży tekst, który nie mieści się w buforze wewnętrznym";

    // Przeniesienie zasobu: globalnyNapis przejmuje bufor.
    globalnyNapis = std::move(tymczasowy);
}
```

Po wyjściu z `inicjalizuj()`:

* `tymczasowy` jest w stanie poprawnym, ale nieokreślonym (ang. _valid but unspecified_) — i tak zostaje zniszczony,
* `globalnyNapis` ma przejęty bufor,
* wszystko jest bezpieczne.

***

#### Podsumowanie

> **Tak — można przenieść zasoby obiektu lokalnego do globalnego.
> Nie — nie można sprawić, żeby obiekt lokalny stał się globalny.**

***

### Co się dzieje w pamięci podczas przenoszenia?

Załóżmy:

```cpp
std::string lokalnyNapis = "bardzo duży tekst";
globalnyNapis = std::move(lokalnyNapis);
```

Poniższe schematy to **uproszczony model**. Rzeczywiste implementacje różnią się szczegółami (np. rozmiar pojemności czy zawartość obiektu źródłowego po przeniesieniu), ale idea jest ta sama.

#### 1. Przed przeniesieniem

W pamięci mamy coś takiego:

```
lokalnyNapis:
    +-----------------------+
    | ptr ---> [bufor]      |
    | size = 18             |
    | capacity = 32         |
    +-----------------------+

globalnyNapis:
    +-----------------------+
    | pusty (nie ma bufora  |
    | na stercie)           |
    | size = 0              |
    +-----------------------+
```

`lokalnyNapis` posiada bufor na stercie (ang. _heap_).
`globalnyNapis` jest pusty.

***

#### 2. Przeniesienie (`std::move`)

`std::move` robi tylko jedno — rzutowanie:

```cpp
static_cast<std::string&&>(lokalnyNapis);
```

Czyli mówi kompilatorowi: **„traktuj `lokalnyNapis` jak r-wartość, możesz zabrać jego zasoby"**.

Samo `std::move` jeszcze nic nie zmienia w pamięci.

***

#### 3. Przenoszący operator przypisania wykonuje właściwą operację

Dla `std::string` wygląda to mniej więcej tak:

```cpp
// Uproszczony model, nie kod z prawdziwej biblioteki.
globalnyNapis.ptr      = lokalnyNapis.ptr;       // przejęcie wskaźnika na bufor
globalnyNapis.size     = lokalnyNapis.size;
globalnyNapis.capacity = lokalnyNapis.capacity;

lokalnyNapis.ptr      = nullptr;                 // obiekt źródłowy "oddaje" bufor
lokalnyNapis.size     = 0;
lokalnyNapis.capacity = 0;                       // dokładne wartości są nieokreślone
```

Efekt w pamięci:

```
globalnyNapis:
    +-----------------------+
    | ptr ---> [bufor]      |  <-- przejęty z lokalnyNapis
    | size = 18             |
    | capacity = 32         |
    +-----------------------+

lokalnyNapis:
    +-----------------------+
    | pusty                 |  <-- poprawny, ale nieokreślony
    | size = 0              |
    +-----------------------+
```

**Bufor nie został skopiowany.**
**Tylko wskaźnik został przeniesiony.**

***

#### 4. Po wyjściu z funkcji `lokalnyNapis` jest niszczony

Ale to już nie ma znaczenia, bo:

* `lokalnyNapis` nie ma już bufora na stercie,
* jego destruktor nie ma czego zwalniać,
* bufor jest teraz własnością `globalnyNapis`.

***

#### Najważniejsze: co się dzieje w pamięci?

* Zasób (np. bufor, uchwyt, plik, mutex, gniazdo) **zmienia właściciela** — z obiektu źródłowego do obiektu docelowego.
* Obiekt źródłowy zostaje sprowadzony do stanu minimalnego, ale nadal poprawnego.
* Nie ma kopiowania danych — przenoszone są tylko wskaźniki lub uchwyty.
* Czas życia obiektów się nie zmienia — zmieniają się tylko właściciele zasobów.

***

#### Dlaczego to jest takie ważne?

Bo przenoszenie:

* jest bardzo szybkie (zwykle kilka instrukcji, niezależnie od rozmiaru danych),
* pozwala uniknąć kopiowania dużych danych,
* umożliwia sprawne działanie nowoczesnych kontenerów (np. `std::vector` przenosi, a nie kopiuje elementy przy powiększaniu),
* jest podstawą działania typów tylko do przenoszenia, takich jak `std::unique_ptr`.

***

## Czy `decltype` zastąpiło `typeof`?

W praktyce **tak**, ale z ważnym zastrzeżeniem:

### `typeof` nie było częścią standardu C++03

`typeof` było **niestandardowym rozszerzeniem kompilatorów** (np. GCC, Clang).

Działało tak:

```cpp
typeof(wyrazenie) zmienna;
```

czyli bardzo podobnie do `decltype(wyrazenie)`.

Przykład (GCC, nie standard C++03):

```cpp
int x = 5;
typeof(x) y = x;   // y jest typu int
```

To było wygodne, ale:

* nie działało w MSVC,
* w trybie ścisłym standardu (np. `-std=c++03` w GCC) trzeba było używać nazwy `__typeof__`,
* nie miało gwarancji przenośności,
* nie miało tak precyzyjnych reguł jak `decltype`.

***

### Czym różni się `decltype` od `typeof`?

#### 1. `decltype` jest standardowe (od C++11)

`typeof` nigdy nie było częścią standardu C++.

#### 2. `decltype` ma precyzyjne reguły określania typu

`decltype` zachowuje:

* referencje,
* `const` i `volatile`,
* kategorię wartości (lvalue, xvalue, prvalue) — dla wyrażeń innych niż sama nazwa zmiennej.

Przykład:

```cpp
int x = 0;
int& r = x;

decltype(r) a = x;   // a jest typu int& (decltype zachowuje referencję)
typeof(r)   b = x;   // b jest typu int (typeof w GCC pomijało referencję)
```

#### 3. Oba nie wykonują wyrażenia

Zarówno `decltype`, jak i `typeof` badają tylko typ wyrażenia, a samego wyrażenia nie obliczają:

```cpp
int f();

decltype(f()) a;   // OK — typ int, funkcja f() nie jest wywoływana
```

#### 4. `decltype` rozróżnia nazwę i wyrażenie

```cpp
int x = 0;

decltype(x)   a = x;   // sama nazwa zmiennej: typ int
decltype((x)) b = x;   // wyrażenie w nawiasach jest lvalue: typ int&
```

`typeof` nie miało takich subtelnych reguł.

***

### Czy w C++03 dało się jakoś obejść brak `decltype`?

Tak, ale tylko częściowo. Typ wyrażenia można było „złapać" w szablonie funkcji, który wnioskuje argument szablonu:

```cpp
#include <iostream>

template <typename T>
void wypiszPodwojona(const T& wartosc)
{
    // T to typ wywnioskowany z argumentu — w ten sposób dało się
    // zadeklarować zmienną o typie wyrażenia bez słowa `auto`.
    T kopia = wartosc;
    std::cout << kopia + kopia << '\n';
}

int main()
{
    wypiszPodwojona(2 + 3);     // T = int
    wypiszPodwojona(1.5 * 2);   // T = double
}
```

Dla trudniejszych przypadków stosowano bardzo skomplikowane triki metaprogramistyczne, które łączyły szablony z operatorem `sizeof`. Zebrano je w bibliotece Boost.Typeof (makro `BOOST_TYPEOF`).

***

### Podsumowanie

> **W C++03 nie istniało `decltype`.**
> Jedynym zbliżonym mechanizmem było niestandardowe rozszerzenie kompilatora `typeof` (np. w GCC), które pozwalało pobrać typ wyrażenia, ale nie było częścią standardu i nie miało tak precyzyjnych reguł jak `decltype` w C++11.

> **Uwaga:** w języku C słowo `typeof` zostało ustandaryzowane dopiero w C23. C++ go nie przejął — odpowiednikiem w C++ jest `decltype`.
