# Poradnik zmian następujących po C++03

Niniejszy poradnik ma na celu przedstawienie i wyjaśnienie wszystkich istotnych zmian, jakie zaszły w języku C++ od czasów standardu C++03. Obecnie obejmuje on zmiany wprowadzone w C++11, C++14, C++17, C++20, C++23 oraz C++26.

> **Uwaga o statusie C++26:** zakres funkcji C++26 został zamknięty w marcu 2026 (posiedzenie w Croydon). Pierwsze głosowanie ISO nad całym standardem (październik 2026) zakończyło się odrzuceniem, głównie z powodu kontraktów; na posiedzeniu w listopadzie komitet zachował kontrakty i wprowadził poprawki, a drugie głosowanie jeszcze trwa. Oznaczenie „C++26” opisuje więc stan niemal ostateczny, ale szczegóły mogą się jeszcze nieznacznie zmienić. Większość nowości C++26 obsługuje dziś w pełni jedynie GCC 16 (kwiecień 2026).

## Jak czytać ten poradnik

Poradnik jest uporządkowany **tematycznie**, a nie chronologicznie. Podstawą jest standard C++11 — to on wprowadził większość zmian, które odróżniają współczesny C++ od C++03. Nowości z późniejszych standardów (C++14, C++17, C++20, C++23, C++26) dopisane są **przy temacie, którego dotyczą**: jako osobne podrozdziały lub krótkie uzupełnienia. Dzięki temu możesz prześledzić rozwój każdej funkcji od jej pierwszego pojawienia się aż do dziś. Wersję standardu widać w nagłówkach, np. `(C++17)`, `(C++20)`, `(C++23)`, `(C++26)`.

Układ dokumentu:

1. **Rozszerzenia rdzenia języka** — zmiany w samym języku (składnia, typy, szablony, moduły, korutyny, refleksja…),
2. **Zmiany w standardowej bibliotece** — nowe kontenery, algorytmy, wątki, formatowanie, zakresy i inne,
3. **Zgodność z C** — co C++ przejął z kolejnych wersji języka C,
4. **Funkcje usunięte lub przestarzałe** — zestawienie tego, czego nie należy już używać, uporządkowane według standardów.

W przykładach polskie nazwy zmiennych i funkcji (`stworzWektor`, `wynik`) służą tylko czytelności tekstu — w prawdziwych programach zwykle używa się nazw angielskich. Nazwy z biblioteki standardowej (`std::vector`, `std::move`, `std::optional`) oczywiście zawsze pozostają w oryginalnej, angielskiej formie.

Przy elementach z C++26 pojawiają się krótkie uwagi o dostępności w kompilatorach, bo nie wszystko jest jeszcze powszechnie obsługiwane.

## Cele projektowe C++11:

**Komitet projektowy starał się trzymać kilku kluczowych założeń:**

* Zachowanie stabilności i kompatybilności ze starszym kodem
* Wprowadzanie nowych możliwości przede wszystkim przez bibliotekę standardową, a nie przez rozszerzanie samego języka
* Usprawnianie C++ tak, by lepiej nadawał się do projektowania systemów i bibliotek, a nie tylko do konkretnych aplikacji
* Zwiększenie bezpieczeństwa typów poprzez bezpieczniejsze alternatywy dla wcześniejszych niebezpiecznych idiomów
* Zwiększenie wydajności i możliwości bezpośredniej pracy z hardware’em
* Dostarczanie właściwych rozwiązań dla realnych problemów
* Ułatwienie nauczania i nauki C++ bez odbierania zaawansowanym programistom potrzebnych im mechanizmów

Duża uwaga poświęcona została początkującym, ponieważ większość programistów zawsze będzie na poziomie „średnio-zaawansowanym / początkującym”, a wielu nigdy nie poszerza swojej wiedzy poza wąski wycinek języka, w którym się specjalizują.

Kolejne standardy (C++14, C++17, C++20, C++23 i C++26) kontynuują te kierunki: upraszczają codzienny kod (`auto`, wiązania strukturalne, `std::print`), zwiększają bezpieczeństwo (koncepty, `std::span`, `std::expected`, a w C++26 kontrakty, utwardzona biblioteka i zachowanie błędne zamiast niezdefiniowanego), przesuwają coraz więcej pracy na czas kompilacji (`constexpr`, `consteval`, refleksja) oraz rozbudowują bibliotekę standardową (zakresy, formatowanie, wątki, asynchroniczność).

***

## Rozszerzenia rdzenia języka C++ (core language)

Jednym z głównych zadań komitetu standaryzacyjnego C++ jest rozwój **rdzenia języka**. W standardach od C++11 wzwyż znacząco ulepszono m.in.:

* wsparcie dla **wielowątkowości**,
* wsparcie dla **programowania generycznego**,
* **jednolitą inicjalizację**,
* oraz **wydajność wykonania**.

### Poprawki wydajności w czasie wykonywania (runtime)

Poniższe funkcje językowe powstały głównie po to, aby poprawić **wydajność czasu wykonania** — zarówno pod względem zużycia pamięci, jak i szybkości obliczeń.

#### Referencje do r‑wartości (rvalue references) i konstruktory przenoszące (move constructors)

##### Tło: jak było w C++03

W C++03 (i wcześniejszych standardach) obiekty tymczasowe — czyli tzw. **r‑wartości** (_rvalues_, bo zwykle pojawiają się po prawej stronie przypisania) — były traktowane tak, jakby miały typ `const T&`.

W praktyce oznaczało to:

* **nie można było ich modyfikować** (przynajmniej w założeniach języka),
* kompilator **nie rozróżniał** ich od zwykłych referencji do stałych (`const T&`),
* w pewnych sytuacjach **dało się je jednak modyfikować** — co było niezamierzoną, ale czasem wykorzystywaną „furtką” językową.

Największy problem: **kosztowne i niepotrzebne głębokie kopiowanie**, które mogło zdarzyć się automatycznie przy przekazywaniu obiektów przez wartość.

***

##### Dlaczego kopiowanie było problemem?

Weźmy `std::vector<T>`. Wewnątrz przechowuje on:

* wskaźnik do tablicy dynamicznej,
* rozmiar,
* pojemność.

W C++03, jeśli funkcja zwracała `std::vector<T>` **przez wartość**, to wyglądało to tak:

1. tworzony był obiekt tymczasowy (r‑wartość),
2. następnie tworzono nowy `std::vector<T>` w miejscu docelowym,
3. **kopiowano wszystkie elementy** z tymczasowego wektora,
4. niszczono obiekt tymczasowy i jego pamięć.

To oznaczało:

* **dużo alokacji**,
* **dużo kopiowania**,
* **dużo czasu straconego na operacje, które nie były potrzebne**.

> **Uwaga:** w C++03 istniała optymalizacja RVO/NRVO (Return Value Optimization), która czasem usuwała to kopiowanie — ale **nie zawsze działała** i nie można było na niej polegać.

***

##### Referencja do r-wartości (`T&&`) i semantyka przenoszenia (move semantics)

C++11 wprowadza nowy typ referencji: **rvalue reference**, zapisywany jako `T&&`.

Pozwala on:

* rozpoznać obiekty tymczasowe,
* **przenosić** zasoby zamiast je kopiować.

***

##### Jak działa przenoszenie?

Dla `std::vector<T>` konstruktor przenoszący:

* przejmuje wskaźnik do tablicy z obiektu tymczasowego,

* zostawia obiekt źródłowy w takim stanie, że jego destruktor niczego już nie zwolni (w typowej implementacji — przez ustawienie wskaźnika na `nullptr`),

* dzięki temu:

  * nie ma kopiowania elementów,
  * tymczasowy obiekt nie zwolni pamięci (bo ma `nullptr`),
  * operacja jest szybka i bezpieczna.

***

##### Automatyczne użycie move

Jeśli funkcja zwraca `std::vector<T>` przez wartość:

```cpp
std::vector<int> stworzWektor()
{
    std::vector<int> wynik = {1, 2, 3};   // zmienna lokalna
    return wynik;                         // zwracana przez wartość
}
```

to:

* przy `return wynik;` kompilator traktuje zmienną lokalną jak **rvalue** (i tak już nie będzie używana),
* jeśli nie pominie kopiowania, automatycznie użyje **konstruktora przenoszącego**,
* nie trzeba zmieniać sygnatury funkcji na `std::vector<T>&&` ani pisać `std::move` w instrukcji `return`.

> **Uwaga:** w tym przykładzie kompilatory zwykle w ogóle pomijają kopiowanie i przenoszenie (_copy elision_ — pominięcie kopiowania; dla zmiennej lokalnej nazywa się to NRVO, ale nie jest ono gwarantowane). Od C++17 pominięcie jest **gwarantowane**, gdy zwracana jest wartość tymczasowa, np. `return std::vector<int>{1, 2, 3};`. Konstruktor przenoszący jest używany tam, gdzie takie pominięcie nie jest możliwe.

**Co dokładnie robi konstruktor przenoszący?** Konstruktor przenoszący `std::vector<T>` może **przenieść** wskaźnik do wewnętrznej tablicy (C‑style array) z obiektu tymczasowego do nowego obiektu docelowego, a następnie ustawić wskaźnik w obiekcie tymczasowym na `nullptr`. Ponieważ obiekt tymczasowy nie będzie już używany, nikt nie spróbuje odczytać tego `nullptr`, a pamięć nie zostanie zwolniona przy jego zniszczeniu. Dzięki temu operacja **omija kosztowne głębokie kopiowanie** i jest bezpieczna oraz niewidoczna dla użytkownika.

> **Uwaga praktyczna:** jeśli używasz starej wersji biblioteki (implementacji zgodnej tylko z C++03), która nie ma konstruktorów przenoszących, wtedy zamiast przeniesienia nastąpi **kopiowanie** (wywołanie konstruktora kopiującego na `const std::vector<T>`), co wiąże się z alokacją pamięci i kopiowaniem elementów.

***

##### `std::move`

* **Nazwane zmienne nigdy nie są rvalue**, nawet jeśli zadeklarowano je jako `T&&`.
* Aby wymusić traktowanie nazwanej zmiennej jak rvalue (czyli umożliwić przeniesienie jej zasobów), używamy:

```cpp
std::move(x);
```

* `std::move` **nie wykonuje przeniesienia** — ono tylko **konwertuje** (poprzez `static_cast`) obiekt do rvalue, co pozwala wywołać konstruktor przenoszący lub operator przenoszący.

**Dodatkowe uwagi o bezpieczeństwie:**

* Po przeniesieniu obiekt źródłowy pozostaje w stanie **określonym, ale nieokreślonym co do wartości** (ang. _valid but unspecified_). Oznacza to, że można go bezpiecznie zniszczyć lub przypisać do niego nową wartość, ale nie należy polegać na jego zawartości.
* Rvalue references są projektowane głównie do obsługi konstruktorów i operatorów przenoszących; modyfikowanie obiektu po przeniesieniu wymaga ostrożności.

Przykład praktyczny:

```cpp
std::string s = "Hello";
std::string t = std::move(s);

// Co jest w s?
// Nie wiadomo. Może być "", może być "Hello", może być coś innego.
// Ale s musi być valid — możesz zrobić:
s = "Nowa wartość";  // OK
```

Najkrótsza możliwa definicja:

> **Obiekt po przeniesieniu jest w stanie poprawnym, ale jego wartości nie wolno używać do żadnych założeń. Możesz go zniszczyć lub nadpisać, ale nie polegać na tym, co w nim zostało.**

***

##### Podsumowanie

###### Po co w ogóle przenosić?

Żeby **uniknąć kosztownego kopiowania dużych zasobów**.

Kopiowanie:

* alokuje nową pamięć,
* kopiuje dane bajt po bajcie,
* jest wolne.

Przenoszenie:

* **zabiera** zasób z obiektu źródłowego,
* **nie kopiuje** danych,
* jest ekstremalnie szybkie (często tylko kilka instrukcji).

To jest różnica między:

* kopiowaniem 1 GB danych,
* a przestawieniem jednego wskaźnika.

***

###### Skąd dokąd się przenosi?

Z **obiektu źródłowego** → do **obiektu docelowego**, zwykle:

* z tymczasowego obiektu (rvalue)

np. `std::string("duży tekst")`

* z obiektu, którego już nie potrzebujesz

np. `std::move(x)`

* z elementu kontenera do innego miejsca

np. podczas `std::vector::push_back`, `emplace_back`, `resize`, `reserve`

**Najprostszy przykład:**

```cpp
std::string s = "bardzo duży tekst...";
std::string t = std::move(s);
```

Co się dzieje?

* `t` **przejmuje** wskaźnik do bufora `s`.
* `s` zostaje w stanie „valid but unspecified”.
* **Nie skopiowano ani jednego znaku**.

To jest powód, dla którego przenoszenie istnieje.

***

###### Dlaczego nie kopiować?

Wyobraź sobie kontener:

```cpp
std::vector<std::string> v;
v.push_back("bardzo duży tekst...");
```

Gdy `vector` się powiększa, musi przenieść wszystkie elementy do nowej pamięci.

Gdyby robił to kopiowaniem:

* każdy element byłby kopiowany,
* każda kopia to alokacja + kopiowanie danych,
* byłoby to _koszmarnie wolne_.

Dzięki przenoszeniu:

* `vector` tylko **przesuwa wskaźniki**,
* operacje są szybkie,
* nie ma zbędnych kopii.

> **Uwaga — `noexcept`:** `std::vector` przenosi elementy przy powiększaniu tylko wtedy, gdy konstruktor przenoszący elementu jest oznaczony `noexcept` (mechanizm `std::move_if_noexcept`). Jeśli mógłby zgłosić wyjątek w połowie operacji, wektor nie potrafiłby przywrócić poprzedniego stanu, więc — o ile typ da się kopiować — **kopiuje**. Własne konstruktory i operatory przenoszące należy więc oznaczać `noexcept`.

***

###### Przenoszenie jest fundamentem nowoczesnego C++

Bez przenoszenia:

* `std::vector` byłby wolny,
* `std::string` byłby wolny,
* `std::unique_ptr` nie mógłby istnieć,
* `std::optional`, `std::variant`, `std::function` byłyby niepraktyczne,
* biblioteka standardowa byłaby znacznie wolniejsza.

Przenoszenie umożliwia:

* zwracanie dużych obiektów z funkcji przez wartość bez narzutu,
* typy, które można tylko przenosić, a nie kopiować (`std::unique_ptr`, `std::thread`, strumienie plikowe),
* wygodne przekazywanie zasobów zarządzanych przez RAII między funkcjami i kontenerami.

**Najkrótsza odpowiedź**:

> **Przenoszenie** pozwala przekazać zasoby z jednego obiektu do drugiego bez kopiowania. Jest używane wszędzie tam, gdzie kopiowanie byłoby zbyt wolne lub niemożliwe.

***

_Zobacz też:_

* **`std::move` - czy mogę przenieść obiekt lokalny do globalnego?**

***

##### Perfect forwarding (perfekcyjne przekazywanie)

Połączenie **referencji do r‑wartości** z pewnymi zmianami w semantyce referencji w kontekście szablonów umożliwiło tzw. **perfect forwarding** (**doskonałe przekierowywanie**).

* W praktyce oznacza to, że funkcja szablonowa może **przekazać dalej** otrzymane argumenty do innej funkcji **bez utraty ich kategorii wartości** (czyli bez „zgniecenia” R-value do L-value lub odwrotnie).

* Mechanizm ten wykorzystuje:

  * **forwarding references** (referencje przekazujące, dawniej nazywane uniwersalne - _universal references_): parametry szablonowe zadeklarowane jako `T&&` w kontekście dedukcji typu,
  * `std::forward<T>(arg)` do zachowania oryginalnej kategorii wartości przy przekazywaniu.

Przykład:

```cpp
void odbierz(const std::string& tekst);   // przeciążenie dla l-wartości (obiektów, które będą dalej używane)
void odbierz(std::string&& tekst);        // przeciążenie dla r-wartości (obiektów tymczasowych)

template <typename T>
void przekaz(T&& argument)   // forwarding reference: T&& w kontekście dedukcji typu
{
    // std::forward zachowuje kategorię wartości argumentu:
    // l-wartość trafi do pierwszego przeciążenia, r-wartość do drugiego.
    odbierz(std::forward<T>(argument));
}

std::string s = "ala";
przekaz(s);                   // l-wartość -> odbierz(const std::string&)
przekaz(std::string("ola"));  // r-wartość -> odbierz(std::string&&)
```

**Dlaczego to jest przydatne?** Umożliwia tworzenie funkcji fabrycznych i konstruktorów pomocniczych, które wywołują właściwy konstruktor docelowego typu bez niepotrzebnych kopii. Przykłady w bibliotece standardowej: `emplace_back`, `std::make_unique`, `std::make_shared` — wszystkie korzystają z perfect forwarding, aby przekazać argumenty bezpośrednio do odpowiedniego konstruktora elementu.

***

##### Podsumowanie techniczne (ważne fakty)

* **Temporaries (tymczasowe obiekty)** są automatycznie rvalue — nie trzeba zmieniać typu zwracanego funkcji na `&&`, aby wywołać konstruktor przenoszący.
* **Konstruktor przenoszący** może „ukraść” zasoby (np. wskaźnik do bufora) i ustawić źródło w stanie bezpiecznym (np. `nullptr`), co eliminuje kosztowną alokację i kopiowanie.
* **`std::move`** to narzędzie do konwersji nazwanej zmiennej na rvalue; samo w sobie nie przenosi zasobów.
* **Perfect forwarding** (w połączeniu z szablonami wariadycznymi) pozwala pisać ogólne funkcje, które przekazują argumenty dalej bez strat wydajnościowych.

##### Uzupełnienie (C++23): uproszczone niejawne przenoszenie przy `return`

Już od C++11 kompilator, widząc `return nazwa;` dla zmiennej lokalnej lub parametru funkcji, najpierw próbuje potraktować ją jak r-wartość — czyli **przenieść**, a nie skopiować. Dlatego **nie należy** pisać `return std::move(nazwa);` — to zwykle wyłącza pominięcie kopiowania (copy elision) i pogarsza wydajność.

Reguła ta miała jednak wyjątki. Do C++20 nie działała dla parametru będącego referencją do r-wartości, bo jego nazwa jest l-wartością, a typ zwracany był referencją:

```cpp
std::string&& przekaz(std::string&& s)
{
    return s;   // C++20: błąd kompilacji (s jest l-wartością, nie da się związać z std::string&&)
                // C++23: poprawne — s jest traktowane jako r-wartość w instrukcji return
}
```

C++23 upraszcza i ujednolica reguły: nazwa zwracanej zmiennej lokalnej lub parametru jest niejawnie traktowana jako r-wartość bez względu na to, czy typ zwracany jest wartością, czy referencją. W praktyce oznacza to, że **pisanie `std::move` w instrukcji `return` pozostaje zbędne** — i teraz dotyczy to większej liczby przypadków.

***

#### `constexpr` – uogólnione wyrażenia stałe

C++ od zawsze rozróżniał **wyrażenia stałe** — wyrażenia, których wartość jest znana i może być obliczona w czasie kompilacji i w czasie wykonywania, np. `3 + 4`. Wyrażenia stałe są okazją do optymalizacji: kompilatory często **wykonują je podczas kompilacji** i **wstawiają wynik na stałe** do wygenerowanego kodu. Ponadto specyfikacja C++ wymaga użycia wyrażeń stałych w niektórych kontekstach (np. przy określaniu rozmiaru tablicy statycznej czy przy wartościach enumeratorów).

##### Problem w C++03

W C++03 nie można było używać wywołań funkcji ani konstruktorów w wyrażeniach stałych, ponieważ kompilator nie miał gwarancji, że funkcja jest rzeczywiście stała:

```cpp
int pobierzTrzy() { return 3; }

int jakasTablica[pobierzTrzy() + 7]; // Utwórz tablicę 10 elementów typu int. Niepoprawny C++ (ill-formed)
```

To nie było poprawne w C++03, ponieważ `pobierzTrzy() + 7` nie jest wyrażeniem stałym. Kompilator C++03 nie miał sposobu, by stwierdzić, czy `pobierzTrzy()` jest rzeczywiście stałe w czasie kompilacji — w teorii taka funkcja mogłaby modyfikować zmienną globalną, wywoływać inne funkcje zależne od stanu programu lub wykonywać operacje niedozwolone w kontekście kompilacyjnym.

***

##### Słowo kluczowe `constexpr`

C++11 wprowadził `constexpr`, które pozwala oznaczyć funkcję, konstruktor lub zmienną jako **możliwą do ewaluacji w czasie kompilacji**:

```cpp
constexpr int pobierzTrzy() { return 3; }

int jakasTablica[pobierzTrzy() + 7]; // Utwórz tablicę 10 elementów typu int. Poprawny C++11
```

Dzięki `constexpr` kompilator może zrozumieć i zweryfikować, że `pobierzTrzy()` jest stałą w czasie kompilacji, i obliczyć jej wynik wtedy, gdy kontekst tego wymaga.

***

##### Co narzuca `constexpr` (wersja C++11) i jak to się rozwinęło

**C++11** — ograniczenia dla funkcji `constexpr`:

* Funkcja `constexpr` **musi** mieć typ zwracany inny niż `void`.
* Ciało funkcji `constexpr` **nie może** deklarować zmiennych lokalnych ani definiować nowych typów; może zawierać tylko deklaracje, puste instrukcje i **jedną** instrukcję `return`.
* Musi istnieć zestaw argumentów, dla których po podstawieniu argumentów wyrażenie w instrukcji `return` daje wyrażenie stałe.

**Przed C++11** wartości zmiennych mogły być używane w wyrażeniach stałych tylko wtedy, gdy były zadeklarowane jako `const`, miały inicjalizator będący wyrażeniem stałym i były typu całkowitego lub wyliczeniowego. **C++11** usunął ograniczenie dotyczące typu — jeśli zmienna jest zadeklarowana jako `constexpr`, nie musi być typu całkowitego ani wyliczeniowego.

**Ewolucja w kolejnych standardach:**

* **C++14** — reguły zostały znacznie poluzowane: `constexpr` może zawierać zmienne lokalne, pętle i instrukcje warunkowe, co pozwala pisać bardziej „normalne” funkcje, które nadal mogą być ewaluowane w czasie kompilacji.
* **C++17** — dodano `if constexpr`, ułatwiające warunkowe generowanie kodu w szablonach (kompilacyjny branching).
* **C++23** — instrukcja `if consteval` oraz dalsze poluzowanie ograniczeń (patrz niżej),
* **C++20** — `constexpr` stało się jeszcze bardziej elastyczne; wprowadzono dodatkowo **`consteval`** (funkcja, która **musi** być wykonana w czasie kompilacji) oraz **`constinit`** (zapewnia inicjalizację statyczną bez ukrytej dynamicznej inicjalizacji).

***

##### (C++14): poluzowane ograniczenia `constexpr`

W C++11 funkcje oznaczone jako `constexpr` mogły zawierać jedynie pojedyncze wyrażenie zwracane (`return expression;`), a także `static_assert` i kilka prostych deklaracji.
C++14 znacząco rozszerza możliwości funkcji `constexpr`, pozwalając wykonywać w czasie kompilacji znacznie bardziej złożone operacje.

Od C++14 funkcje `constexpr` mogą zawierać:

* **Dowolne deklaracje**, z wyjątkiem:

  * zmiennych `static` lub `thread_local`,
  * deklaracji zmiennych bez inicjalizatora.

* **Instrukcje warunkowe**: `if`, `switch`.

* **Pętle**, w tym pętle `for`, `while`, a także pętlę po zakresie (`range‑based for`).

* **Instrukcje modyfikujące obiekty**, pod warunkiem że:

  * obiekt powstał w trakcie ewaluacji stałej (`constexpr`),
  * oraz jego czas życia rozpoczął się w obrębie funkcji `constexpr`.

  Obejmuje to również wywołania nie‑`const` metod oznaczonych jako `constexpr`.

Instrukcja `goto` pozostaje zabroniona w funkcjach `constexpr`.

W C++11 wszystkie niestatyczne metody oznaczone jako `constexpr` były **implicitnie `const`** względem `this`.
C++14 usuwa to ograniczenie — metody `constexpr` mogą być nie‑`const`.
Jednak zgodnie z powyższymi zasadami, mogą modyfikować tylko te obiekty, których czas życia rozpoczął się w trakcie ewaluacji stałej.

Poluzowanie ograniczeń `constexpr` w C++14 umożliwia tworzenie bardziej złożonych algorytmów wykonywanych w czasie kompilacji, co stanowi fundament dla dalszych rozszerzeń w C++17 i C++20.

###### Uzupełnienie (C++20): dalsze rozszerzenie `constexpr`

C++20 znosi kolejne ograniczenia funkcji `constexpr`:

* **Funkcje wirtualne** — funkcja `constexpr` może być wirtualna:

```cpp
struct Figura
{
    constexpr virtual double pole() const = 0;
};

struct Kolo : Figura
{
    double r;
    constexpr double pole() const override { return 3.14159 * r * r; }
};
```

* **`try`/`catch`** — bloki `try`/`catch` są dozwolone w funkcjach `constexpr`, ale rzucanie wyjątków nadal powoduje błąd kompilacji gdy funkcja jest wywoływana w kontekście stałym.

* **`dynamic_cast` i `typeid`** — dozwolone w kontekście `constexpr` gdy wynik jest znany w czasie kompilacji.

* **`union`** — zmiana aktywnego pola unii dozwolona w `constexpr`.

* **Alokacja pamięci** — `new` i `delete` dozwolone wewnątrz `constexpr` pod warunkiem, że pamięć zostanie zwolniona przed końcem obliczenia (brak trwałej alokacji constexpr).

* **Zmienne bez inicjalizatora** — w funkcji `constexpr` można zadeklarować zmienną bez wartości początkowej (np. `int x;`), o ile zostanie ona przypisana przed użyciem.

* **Destruktory `constexpr`** — destruktor też może być `constexpr`, więc typy z nietrywialnym destruktorem mogą być używane w wyrażeniach stałych.

* **`std::is_constant_evaluated()`** — funkcja pozwalająca sprawdzić, czy kod jest właśnie wykonywany w czasie kompilacji (w C++23 zastępuje ją wygodniejsze `if consteval`).

###### Uzupełnienie (C++23): dalsze luzowanie ograniczeń `constexpr`

C++23 znosi kolejne ograniczenia funkcji `constexpr`:

* **Zmienne nieliteralnych typów, etykiety i `goto`** — mogą pojawić się w funkcji `constexpr`, o ile nie zostaną wykonane podczas obliczania w czasie kompilacji. Wcześniej samo ich istnienie w ciele funkcji uniemożliwiało oznaczenie jej jako `constexpr`.

* **Zmienne `static constexpr`** — dozwolone w ciele funkcji `constexpr`:

```cpp
constexpr int nazwaMiesiaca(int numer)
{
    static constexpr int tablica[] = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
    return tablica[numer];   // C++23: poprawne; wcześniej static w funkcji constexpr był zabroniony
}
```

* **Funkcja `constexpr` nie musi mieć żadnego wywołania stałego** — do C++20 program był źle sformowany (bez wymaganej diagnostyki), jeśli dla funkcji `constexpr` nie istniał żaden zestaw argumentów dający wyrażenie stałe. C++23 znosi tę regułę, więc `constexpr` można dodać także do funkcji, która w praktyce (np. na niektórych platformach) nigdy nie da się obliczyć w czasie kompilacji.

* **Referencje „nieznanego pochodzenia”** — referencja będąca parametrem funkcji może być użyta w wyrażeniu stałym, jeśli sama operacja nie zależy od wartości obiektu:

```cpp
void f(const std::array<int, 3>& tablica)
{
    constexpr auto rozmiar = tablica.size();   // C++20: błąd (tablica to referencja nieznanego pochodzenia)
                                               // C++23: poprawne — rozmiar zależy tylko od typu
}
```

###### Uzupełnienie (C++26): dalsze luzowanie ograniczeń `constexpr`

C++26 kontynuuje przesuwanie granicy tego, co można wykonać w czasie kompilacji:

* **Wyjątki.** Instrukcje `throw` i `try … catch` mogą wystąpić w obliczeniach stałych. Jeśli wyjątek zostanie przechwycony w trakcie obliczania, wynik jest poprawny; jeśli wyjątek „ucieknie” poza obliczenie, jest ono po prostu niestałe (błąd kompilacji, gdy wymagano stałej):

```cpp
constexpr int bezpiecznie_dziel(int a, int b)
{
    try
    {
        if (b == 0)
        {
            throw std::invalid_argument("dzielenie przez zero");
        }
        return a / b;
    }
    catch (const std::invalid_argument&)
    {
        return 0;   // wyjątek obsłużony wewnątrz obliczenia — to jest dozwolone
    }
}

static_assert(bezpiecznie_dziel(8, 2) == 4);
static_assert(bezpiecznie_dziel(8, 0) == 0);   // C++26: poprawne; wcześniej throw w constexpr był zabroniony
```

Dzięki temu w czasie kompilacji działają także kontenery i algorytmy biblioteki standardowej, które mogą zgłaszać wyjątki.

* **Rzutowanie `void*` na wskaźnik innego typu** (`static_cast<T*>(wskaznik_void)`) — dozwolone, o ile wskaźnik pierwotnie wskazywał obiekt typu `T`. Umożliwia to implementację w `constexpr` mechanizmów takich jak `std::any` czy `std::function` (wymazywanie typu).
* **Placement `new`** (`new (adres) T(…)`) — dozwolony; wcześniej wolno było używać tylko `std::construct_at`.
* **Dziedziczenie wirtualne** — klasy z wirtualnymi klasami bazowymi można tworzyć i wykorzystywać w czasie kompilacji.
* **Wiązania strukturalne** mogą być `constexpr`: `constexpr auto [a, b] = std::pair{1, 2};`, oraz można je wiązać z referencjami do obiektów stałych.
* **Trywialne unie.** Unia zawierająca składowe z nietrywialnymi konstruktorami (np. `std::string`) ma teraz trywialny konstruktor i destruktor, więc można jej użyć jako „surowego miejsca” na obiekt, który zostanie utworzony później, także w obliczeniach stałych:

```cpp
constexpr int f()
{
    union { int s[4]; };               // C++26: nienazwana unia jako miejsce na obiekty
    new (&s[0]) int(1);                // początek życia obiektów przez placement new
    new (&s[1]) int(2);
    return s[0] + s[1];
}

static_assert(f() == 3);
```

> **Dostępność:** wyjątki w `constexpr` obsługuje GCC 16; pozostałe elementy zależą od wersji kompilatora.

***

##### Różnica między `constexpr` i `consteval` oraz `constinit`

* **`constexpr`** — funkcja, konstruktor lub zmienna **może** być ewaluowana w czasie kompilacji, ale nie jest to obowiązkowe. Jeśli wywołanie ma nie‑stałe argumenty lub kontekst nie wymaga ewaluacji w czasie kompilacji, zachowuje się jak zwykła funkcja wykonywana w czasie działania programu (runtime).
* **`consteval`** — wywołanie **zawsze** musi być obliczone w czasie kompilacji; wywołanie w kontekście runtime powoduje błąd kompilacji.
* **`constinit`** — specyfikator dla zmiennych statycznych/plikowych, który **gwarantuje** inicjalizację w czasie kompilacji (statyczną) i zapobiega ukrytej, późnej inicjalizacji dynamicznej; `constinit` nie czyni zmiennej `const`.

Przykład `consteval`:

```cpp
// funkcja musi być ewaluowana w czasie kompilacji
consteval int kwadrat(int x) { return x * x; }

constexpr int a = kwadrat(3); // OK — wywołanie wykonane w czasie kompilacji
int b = kwadrat(4); // OK — argument jest stałą, więc wywołanie da się obliczyć w czasie kompilacji
int n = 4;
// int c = kwadrat(n); // Błąd kompilacji: n nie jest stałą, a kwadrat() musi być obliczone w czasie kompilacji
```

Przykład `constexpr`:

```cpp
// może być ewaluowane w czasie kompilacji, ale nie musi
constexpr int dodaj(int x, int y) { return x + y; }

int main()
{
    constexpr int c = dodaj(2, 3); // ewaluacja w czasie kompilacji — c == 5
    int p = 10, q = 20;
    int d = dodaj(p, q); // wywołanie w czasie wykonywania — d obliczone w runtime
}
```

Przykład `constinit`:

```cpp
// gwarantuje inicjalizację statyczną, ale nie czyni zmiennej const
constinit int licznikGlobalny = 0; // musi być zainicjalizowane statycznie

int main()
{
    licznikGlobalny = 5; // dozwolone — constinit nie oznacza const
}
```

**Dodatkowe uwagi praktyczne**

* `constexpr` jest elastyczne i przydatne, gdy chcemy, aby funkcja lub wartość była użyteczna zarówno w kontekstach kompilacyjnych, jak i w runtime.
* `consteval` stosujemy, gdy wynik **zawsze** musi być znany na etapie kompilacji (np. generowanie stałych parametrów szablonów, walidacje kompilacyjne).
* `constinit` używamy dla zmiennych statycznych, które muszą być zainicjalizowane w fazie inicjalizacji statycznej programu (bardzo wczesny etap uruchamiania programu w C++, zanim jeszcze zacznie się wykonywanie funkcji main() ), aby uniknąć problemów z kolejnością inicjalizacji (static initialization order fiasco), ale gdy chcemy móc je modyfikować później.
* `constinit` nie zastępuje `constexpr` — można użyć obu razem tylko wtedy, gdy sens ma jednoczesna statyczna inicjalizacja i stałość (choć `constexpr` zmienna jest już `const`, więc `constinit` z `constexpr` zwykle nie ma sensu).

**Kiedy kompilator wykona ewaluację w czasie kompilacji?**

* Kontekst wymuszający ewaluację: inicjalizacja `constexpr`, rozmiar tablicy wymagający wyrażenia stałego, wartość parametru szablonu nie‑typowego (non-type template parameter), lub inne miejsca, gdzie specyfikacja wymaga wyrażenia stałego.
* Jeśli kontekst nie wymaga ewaluacji, `constexpr` funkcja może zostać wykonana w runtime; `consteval` nigdy nie — każde wywołanie musi być skompilowane.

**Błędy i diagnostyka**

* Wywołanie `consteval` poza kontekstem kompilacyjnym generuje błąd kompilacji.
* Wywołanie `constexpr` z argumentami, które nie dają wyrażenia stałego, nie jest błędem — po prostu wynik nie będzie wyrażeniem stałym i obliczenie nastąpi w runtime.
* `constinit` spowoduje błąd, jeśli inicjalizacja nie jest statyczna (tj. nie może być wykonana w fazie inicjalizacji statycznej).

***

##### (C++23): `if consteval`

C++20 dodało funkcję `std::is_constant_evaluated()`, która pozwala sprawdzić, czy kod jest właśnie wykonywany w czasie kompilacji. Miała ona jednak pułapki:

* `if constexpr (std::is_constant_evaluated())` jest **zawsze prawdziwe** (warunek `if constexpr` sam jest wyrażeniem stałym), więc taki zapis jest błędem logicznym,
* w zwykłej gałęzi `if (std::is_constant_evaluated())` nie można wywołać funkcji `consteval`.

C++23 wprowadza dla tego celu osobną instrukcję: **`if consteval`**.

```cpp
int licznikWywolan = 0;   // zwykła zmienna globalna

constexpr int kwadrat(int x)
{
    if consteval
    {
        // Ta gałąź wykonuje się TYLKO podczas obliczania w czasie kompilacji.
        return x * x;
    }
    else
    {
        // Ta gałąź wykonuje się w czasie działania programu.
        // Tutaj wolno użyć kodu, który nie jest stały (np. zmiennej globalnej).
        ++licznikWywolan;
        return x * x;
    }
}

constexpr int a = kwadrat(5);   // czas kompilacji — gałąź if consteval
int b = kwadrat(licznikWywolan);   // argument nie jest stałą — czas działania, gałąź else
```

Zasady:

* **klamry są obowiązkowe** — zarówno po `if consteval`, jak i po `else`,
* gałąź `else` jest opcjonalna,
* istnieje też forma zaprzeczona `if !consteval { ... }` (wykonuje się w czasie działania programu),
* w gałęzi `if consteval` wolno wywoływać funkcje `consteval`:

```cpp
consteval int tylkoWKompilacji(int x)
{
    return x + 1;
}

constexpr int f(int x)
{
    if consteval
    {
        return tylkoWKompilacji(x);   // poprawne: tu każde wywołanie jest wykonywane w czasie kompilacji
    }
    else
    {
        return x + 1;
    }
}
```

###### Propagacja `consteval` w górę (immediate-escalating functions)

Jeśli funkcja `constexpr` (w tym szablon funkcji lub lambda) wywołuje funkcję `consteval` z argumentem, który nie jest stałą w miejscu definicji, od C++23 taka funkcja staje się **niejawnie `consteval`**, zamiast powodować błąd kompilacji:

```cpp
consteval int podwoj(int x)
{
    return 2 * x;
}

template <typename T>
constexpr int f(T t)
{
    return podwoj(t);   // t nie jest stałą -> f staje się niejawnie consteval
}

constexpr int wynik = f(21);   // poprawne: f(21) jest obliczane w czasie kompilacji
// int n = 5;
// f(n);                       // błąd: f jest teraz consteval, a n nie jest stałą
```

Dzięki temu szablony ogólnego przeznaczenia mogą wywoływać funkcje `consteval` bez ręcznego dopisywania `consteval` wszędzie w górę łańcucha wywołań.

***

##### Zmienne constexpr

Przed C++11 tylko stałe integralne mogły być używane w stałych wyrażeniach.

C++11 pozwala:

```cpp
constexpr double PRZYSPIESZENIE_GRAWITACYJNE_ZIEMI = 9.8;
constexpr double PRZYSPIESZENIE_GRAWITACYJNE_KSIEZYCA = PRZYSPIESZENIE_GRAWITACYJNE_ZIEMI / 6.0;
```

Zmienne `constexpr`:

* Zmienne oznaczone `constexpr` są **zawsze `const`** i muszą mieć inicjalizator będący stałym wyrażeniem.
* Dzięki C++11 można definiować `constexpr` zmienne nie tylko całkowite.

***

##### `constexpr` dla typów użytkownika i dodatkowe wymagania

* Konstruktory mogą być oznaczone jako `constexpr`, co pozwala tworzyć obiekty typu użytkownika w czasie kompilacji — pod warunkiem, że spełniają wszystkie wymagania `constexpr` obowiązujące w danym standardzie.
* W C++11 ciało konstruktora `constexpr` mogło zawierać **wyłącznie deklaracje i puste instrukcje** (czyli nie mogło zawierać instrukcji wykonawczych, deklaracji zmiennych lokalnych ani definicji typów). Od C++14 (a w kolejnych standardach jeszcze bardziej) ograniczenia te zostały znacząco poluzowane.
* Destruktory typów, które mają być używane w kontekście wyrażeń stałych, **muszą być trywialne** (do C++17; od C++20 destruktor może być też `constexpr`) — czyli takie, które **nie mają własnego ciała**, **nie wykonują żadnego kodu**, **nie zwalniają zasobów**, **nie są zdefiniowane przez użytkownika**, a ich implementację generuje automatycznie kompilator. Trywialny destruktor jest „pusty” i może zostać całkowicie pominięty podczas ewaluacji kompilacyjnej.
* **Konstruktor kopiujący**, a także inne funkcje członkowskie (np. operatory), w typie posiadającym konstruktory `constexpr` **zwykle również powinny być oznaczone jako `constexpr`**, aby umożliwić zwracanie obiektów przez wartość z funkcji `constexpr` oraz wykonywanie operacji na tych obiektach w czasie kompilacji. Bez tego obiekt mógłby „stracić constexpr‑owość” podczas kopiowania lub operacji.

Przykład:

```cpp
struct Wektor2
{
    double x, y;

    // Konstruktor constexpr — może być używany w czasie kompilacji
    constexpr Wektor2(double x, double y)
        : x(x), y(y)
    {
        // W C++11 ciało konstruktora constexpr nie mogło zawierać
        // żadnych instrukcji wykonawczych — tylko inicjalizator i puste instrukcje.
    }

    // Funkcja członkowska constexpr — może być ewaluowana w czasie kompilacji
    constexpr double norma2() const
    {
        return x * x + y * y;
    }
};
```

**Ograniczenia (C++11):**

* ciało konstruktora `constexpr` może zawierać tylko deklaracje i puste instrukcje,
* destruktor musi być trywialny (czyli generowany automatycznie, bez kodu wykonywalnego).

> Od C++14 i C++20 zasady są znacznie luźniejsze — można używać zmiennych lokalnych, pętli, instrukcji warunkowych, a destruktory nie muszą już być trywialne, o ile spełniają wymagania ewaluacji kompilacyjnej.

**Zachowanie wywołań `constexpr` z nie‑stałymi argumentami**

Jeżeli funkcja lub konstruktor `constexpr` zostanie wywołany z argumentami, które **nie są** wyrażeniami stałymi, to wywołanie zachowuje się tak, jakby funkcja nie była `constexpr` — jest wykonywane w czasie wykonywania programu, a wynik **nie** jest wyrażeniem stałym. Podobnie, jeśli po podstawieniu argumentów wyrażenie w instrukcji `return` nie daje wyrażenia stałego, wynik nie jest stały.

**Praktyczne przykłady:**

**C++14 pętla w `constexpr`:**

```cpp
constexpr int silnia(int n)
{
    int r = 1;
    for (int i = 2; i <= n; ++i) r *= i;
    return r;
}
constexpr int s6 = silnia(6); // OK w C++14+
```

**C++17 if constexpr:**

```cpp
template<typename T>
constexpr auto id(T x)
{
    if constexpr (std::is_integral_v<T>) return x + 1;
    else return x;
}
```

**C++20 consteval:**

```cpp
consteval int kwadratCt(int x) { return x * x; }
constexpr int a = kwadratCt(3); // OK
// int n = 4; int b = kwadratCt(n); // błąd: n nie jest stałą, a funkcja musi być wywołana w czasie kompilacji
```

**Uwaga o rzeczywistej ewaluacji**

Nawet jeśli funkcja jest oznaczona `constexpr`, kompilator wykona jej obliczenie w czasie kompilacji **tylko wtedy, gdy kontekst tego wymaga** (np. inicjalizacja `constexpr`, rozmiar tablicy, wartość non-type template parameter). `consteval` natomiast wymusza kompilacyjną ewaluację.

**Krótkie podsumowanie**

* **`constexpr`** umożliwia definiowanie funkcji, konstruktorów i zmiennych, które **mogą** być obliczane w czasie kompilacji; reguły były stopniowo poluzowywane od C++11 do C++23.
* **`consteval`** (C++20) wymusza kompilacyjną ewaluację.
* Mechanizmy `constexpr` i pokrewne są fundamentem wydajnego metaprogramowania, bezpiecznej inicjalizacji statycznej i optymalizacji w nowoczesnym C++.

***

#### Modyfikacja definicji typu POD (plain old data)

W C++03 klasa, struktura lub `union` musiały spełniać wiele sztywnych zasad, aby zostać uznane za **POD** (plain old data).

Typy POD:

* **miały układ pamięci zgodny z językiem C**,
* mogły być **statycznie inicjalizowane**,
* mogły być bezpiecznie kopiowane za pomocą `memcpy`.

Problem polegał na tym, że zasady były **zbyt restrykcyjne**. Przykład:

Jeśli ktoś miał poprawny typ POD w C++03 i dodał do niego **jedną funkcję wirtualną**, to:

* typ przestawał być POD,
* nie mógł być statycznie inicjalizowany,
* tracił zgodność z C,

mimo że **układ pamięci wcale się nie zmieniał**.

***

C++11 rozwiązał ten problem, dzieląc pojęcie POD na dwa osobne pojęcia:

* **trivial** (typ trywialny),
* **standard-layout** (typ o standardowym układzie pamięci).

Dzięki temu można mieć typ zgodny z C, ale niekoniecznie trywialny — albo odwrotnie.

##### Typ _trivial_ (trywialny)

Typ trywialny:

* może być **statycznie inicjalizowany**,
* można go kopiować przez `memcpy`,
* jego „czas życia” zaczyna się, gdy tylko pamięć zostanie przydzielona (nie czeka na wykonanie konstruktora).

Aby klasa/struct/union była **trivial**, musi:

1. Mieć trywialny konstruktor domyślny (może być `= default;`).
2. Mieć trywialne konstruktory kopiujące i przenoszące.
3. Mieć trywialne operatory przypisania (kopiujące i przenoszące).
4. Mieć trywialny destruktor (nie może być wirtualny).

Dodatkowe zasady:

* konstruktor jest trywialny tylko wtedy, gdy klasa **nie ma funkcji wirtualnych** i **nie ma wirtualnych klas bazowych**,
* operacje kopiowania/przenoszenia są trywialne tylko wtedy, gdy **wszystkie pola niestatyczne** są trywialne.

***

##### Typ _standard-layout_ (standardowy układ pamięci)

Typ standard-layout ma układ pamięci zgodny z językiem C. Klasa/struct/union jest standard-layout, jeśli:

1. Nie ma funkcji wirtualnych.
2. Nie ma wirtualnych klas bazowych.
3. Wszystkie jej pola niestatyczne mają **ten sam poziom dostępu** (wszystkie publiczne, albo wszystkie prywatne itd.).
4. Wszystkie pola niestatyczne, włącznie z odziedziczonymi, znajdują się w **tej samej klasie** w hierarchii (tzn. nie są rozproszone po różnych poziomach w sposób łamiący regułę).
5. Te zasady muszą być spełnione również przez wszystkie klasy bazowe.
6. Nie ma klasy bazowej tego samego typu, co pierwsze zdefiniowane pole niestatyczne.

***

##### Kiedy typ jest POD?

W C++11 typ (class/struct/union) jest POD, jeśli:

* jest **trivial**,
* jest **standard-layout**,
* wszystkie jego pola niestatyczne i klasy bazowe również są POD.

> **Uwaga:** od C++20 cecha `std::is_pod` jest **przestarzała** — zamiast niej sprawdza się osobno `std::is_trivial` i `std::is_standard_layout`.

***

##### Dlaczego to rozdzielono?

Dzięki temu można mieć:

* typ **standard-layout**, ale nie trywialny (np. ma skomplikowany konstruktor, ale układ pamięci zgodny z C),

* typ **trivial**, ale nie standard-layout (np. ma pola publiczne i prywatne, ale nadal można go kopiować `memcpy`).

To daje programiście dużo większą elastyczność niż w C++03.

***

##### Krótkie przykłady: różnica między typem _trivial_ a _standard-layout_

Poniższe przykłady pokazują, że:

* typ może być **trywialny**, ale **nie** mieć standardowego układu pamięci,
* typ może mieć **standardowy układ pamięci**, ale **nie** być trywialny.

**Przykład 1 — typ trywialny **i** standard-layout**

```cpp
struct Punkt
{
    int wspolrzednaX;
    int wspolrzednaY;
};
// Konstruktor domyślny, kopiujący, przenoszący i destruktor są generowane
// automatycznie i są trywialne. Układ pamięci jest zgodny z C.
```

**Przykład 2 — typ standard-layout, ale _nietrywialny_**

```cpp
struct TypStandardLayoutAleNietrywialny
{
    int poleA;
    int poleB;

    ~TypStandardLayoutAleNietrywialny()
    {
        // Użytkownik zdefiniował destruktor → destruktor nie jest trywialny.
    }
};
// Układ pamięci nadal jest zgodny z C, ale typ nie jest trywialny.
```

**Przykład 3 — typ trywialny, ale **nie** standard-layout**

```cpp
struct TypTrywialnyAleNieStandardLayout
{
public:
    int polePubliczne;

private:
    int polePrywatne;
};
// Wszystkie specjalne funkcje są trywialne, ale różne poziomy dostępu pól
// łamią zasady standard-layout.
```

##### Uzupełnienie (C++23): kolejność niestatycznych pól w pamięci

Do C++20 standard gwarantował rosnące adresy pól tej samej klasy tylko wtedy, gdy miały **ten sam poziom dostępu** (`public`, `protected`, `private`). Kolejność pól o różnych poziomach dostępu była nieokreślona.

C++23 usuwa to wyjątek: niestatyczne pola klasy (nie unii) są układane w pamięci **zgodnie z kolejnością deklaracji**, niezależnie od poziomu dostępu:

```cpp
struct Mieszana
{
public:
    int a;
private:
    int b;
public:
    int c;
};
// C++11–C++20: układ pól a, b, c przy różnych poziomach dostępu nie był gwarantowany.
// C++23: adresy rosną zgodnie z kolejnością deklaracji: &a < &b < &c.
```

W praktyce wszystkie popularne kompilatory układały pola w ten sposób już wcześniej, więc zmiana głównie porządkuje standard. Nie zmienia ona definicji typu _standard-layout_ (typ z polami o różnych poziomach dostępu nadal nim nie jest).

***

### Ulepszenia wydajności kompilacji w rdzeniu języka

#### `extern template`

W C++03 kompilator **musi** instancjonować szablon za każdym razem, gdy w danej jednostce kompilacji pojawia się jego pełna specjalizacja. Jeśli ten sam szablon jest używany w wielu plikach `.cpp`, to:

> kompilator generuje jego kod **w każdym pliku osobno**, co może **drastycznie wydłużyć czas kompilacji**.

W C++03 nie dało się temu zapobiec.

C++11 wprowadził rozwiązanie: **`extern template`**, działające podobnie jak `extern` przy zmiennych.

W C++03 wymuszenie instancjonowania wyglądało tak:

```cpp
template class std::vector<MojaKlasa>;
```

W C++11 można napisać:

```cpp
extern template class std::vector<MojaKlasa>;
```

co mówi kompilatorowi:

> „Nie instancjonuj tego szablonu w tym pliku — instancjonacja będzie gdzie indziej”.

Faktyczne instancjonowanie wykonuje się wtedy tylko w jednym pliku `.cpp`, za pomocą `template class std::vector<MojaKlasa>;`. To pozwala znacząco skrócić czas kompilacji dużych projektów.

***

### Ulepszenia użyteczności rdzenia języka

Te funkcje mają przede wszystkim **ułatwić korzystanie z języka** — poprawić czytelność, bezpieczeństwo typów i zmniejszyć powtarzalność kodu.

#### Listy inicjalizacyjne

##### Listy inicjalizacyjne w C++03

C++03 odziedziczył listy inicjalizacyjne z języka C. Struktura lub tablica otrzymuje listę wartości w nawiasach klamrowych `{}`, w kolejności zgodnej z definicją pól w strukturze. Listy inicjalizacyjne są rekurencyjne — więc tablica struktur lub struktura zawierająca inne struktury może z nich korzystać.

Przykład:

```cpp
struct FloatOrazInt
{
    float pierwsza;
    int druga;
};

FloatOrazInt skalar = { 0.43f, 10 }; // Jeden obiekt, z pierwsza = 0.43f i druga = 10

FloatOrazInt tablicaObiektow[] =
{
    { 13.4f, 3 }, { 43.28f, 29 }, { 5.934f, 17 } // Tablica trzech obiektów
};
```

To jest bardzo przydatne do statycznych list lub inicjalizacji struktury do pewnej wartości. C++ oferuje też konstruktory do inicjalizacji obiektów, ale często nie są one tak wygodne jak listy inicjalizacyjne.

Jednak w C++03 listy inicjalizacyjne działały **tylko** dla struktur/klas zgodnych z definicją POD (plain old data).

***

##### Listy inicjalizacyjne dla wszystkich klas

W C++11 listy inicjalizacyjne zostały rozszerzone i mogą być używane dla **wszystkich typów**, w tym:

* klas z konstruktorami,
* kontenerów standardowej biblioteki (`std::vector`, `std::map`, …),
* typów użytkownika.

Mechanizm opiera się na szablonie:

```cpp
std::initializer_list<T>
```

Można go użyć w konstruktorze:

```cpp
using std::initializer_list;

class KlasaSekwencji
{
public:
    KlasaSekwencji(initializer_list<int> lista);
};
```

Dzięki temu można tworzyć obiekty w prosty sposób:

```cpp
KlasaSekwencji jakasSekwencja = { 1, 4, 5, 6 };
```

Taki konstruktor nazywa się **konstruktorem listy inicjalizacyjnej** (initializer-list constructor) i ma specjalne znaczenie podczas tzw. **jednolitej inicjalizacji** (uniform initialization).

***

##### Czym jest `std::initializer_list`?

`std::initializer_list` to pełnoprawny typ biblioteczny w C++11.

Cechy:

* kompilator potrafi tworzyć go automatycznie z `{}` bez podawania typu,
* można go tworzyć jawnie:

```cpp
std::initializer_list<int> lista { 1, 2, 3 };
```

* kopiowanie jest tanie — zwykle implementacja to para wskaźników (`begin`, `end`),
* elementy są **stałe** — nie można ich modyfikować ani przenosić.

***

##### Użycie w zwykłych funkcjach

Nie tylko konstruktory mogą przyjmować `initializer_list`. Zwykłe funkcje również:

```cpp
using std::initializer_list;

void nazwaFunkcji(initializer_list<float> lista); // Kopiowanie jest tanie; patrz wyżej

nazwaFunkcji({ 1.0f, -3.45f, -0.4f });
```

Standardowe funkcje `std::min` i `std::max` mają wersje przyjmujące `initializer_list`.

***

##### Inicjalizacja kontenerów STL

Od C++11 można wygodnie inicjalizować kontenery standardowe:

```cpp
using std::string;
using std::vector;

vector<string> wektor1 = { "xyzzy", "blabla", "abrakadabra" };
vector<string> wektor2 = vector<string>({ "xyzzy", "blabla", "abrakadabra" });
vector<string> wektor3{ "xyzzy", "blabla", "abrakadabra" }; // zobacz „Ujednolicona inicjalizacja”
```

To ogromne ułatwienie w porównaniu z C++03, gdzie trzeba było ręcznie wywoływać `push_back`.

***

#### Ujednolicona inicjalizacja (Uniform initialization)

C++03 miał wiele problemów związanych z inicjalizacją typów. Istnieje kilka sposobów, aby to zrobić, a niektóre z nich dają różne rezultaty, jeśli zamieni się je miejscami. Tradycyjna składnia konstruktora, na przykład, może wyglądać jak deklaracja funkcji, i trzeba podejmować dodatkowe kroki, aby kompilator — zgodnie z zasadą **most vexing parse** — nie pomylił jej z taką deklaracją.

W C++03 tylko typy **POD** i agregaty mogły być inicjalizowane listami `{ ... }`:

```cpp
JakisTyp zmienna = { /* wartości */ };
```

C++11 wprowadza **ujednoliconą inicjalizację**, która działa dla każdego typu — zarówno struktur, jak i klas z konstruktorami. Rozszerza ona składnię list inicjalizacyjnych i eliminuje wiele niejednoznaczności związanych z wcześniejszymi formami inicjalizacji.

Przykład:

```cpp
struct FloatOrazInt1
{
    int x;
    double y;
};

struct FloatOrazInt2
{
private:
    int x;
    double y;

public:
    FloatOrazInt2(int xParam, double yParam)
        : x{ xParam }, y{ yParam } // inicjalizacja pól za pomocą list inicjalizacyjnych
    {
    }
};

FloatOrazInt1 var1{ 5, 3.2 }; // inicjalizacja jak agregat — każde pole dostaje wartość z listy
FloatOrazInt2 var2{ 2, 4.3 }; // wywołanie konstruktora klasy
```

Inicjalizacja `var1` zachowuje się dokładnie tak, jak gdyby była to inicjalizacja agregatu. Oznacza to, że każdy element danych obiektu będzie po kolei inicjalizowany przez kopiowanie z odpowiadającej mu wartości z listy inicjalizacyjnej. Tam, gdzie to potrzebne, zostanie użyta niejawna konwersja typów. Jeśli taka konwersja nie istnieje albo istnieje tylko konwersja zawężająca, program jest niepoprawny. Inicjalizacja `var2` wywołuje konstruktor.

Jeśli potrzebna jest konwersja typu, kompilator ją wykona — ale **niedozwolone są konwersje zawężające** (np. `double → int` bez jawnego rzutowania).

***

Można też zwracać obiekty za pomocą `{}` bez podawania typu:

```cpp
using std::string;

struct IdString
{
    string nazwa;
    int identyfikator;
};

IdString pobierzString()
{
    return { "foo", 42 }; // kompilator sam dopasowuje typ i tworzy tymczasowy IdString
}
```

##### Uwaga o konstruktorach list inicjalizacyjnych

Jeśli klasa ma konstruktor:

```cpp
NazwaTypu(initializer_list<T>);
```

to **ma on pierwszeństwo** przed innymi konstruktorami, jeśli tylko lista `{}` pasuje typem. Przykład:

```cpp
std::vector<int> wektor{ 4 };
```

To **nie** tworzy wektora o rozmiarze 4. Zamiast tego wywoływany jest konstruktor:

```cpp
vector(initializer_list<int>); // tworzy wektor z jednym elementem: 4
```

Aby utworzyć wektor o rozmiarze 4, trzeba użyć klasycznej składni:

```cpp
std::vector<int> wektor(4); // poprawnie: wektor o rozmiarze 4
```

***

##### Dodatkowe uwagi i doprecyzowania (ważne dla początkującego)

* **Uniform initialization** ujednolica składnię i pomaga uniknąć „most vexing parse”, ponieważ zapis z nawiasami klamrowymi `{}` nie jest interpretowany jako deklaracja funkcji.
* **Konstruktor listy inicjalizacyjnej** (`initializer_list` constructor) ma priorytet przy dopasowaniu przeciążeń, co może czasem prowadzić do zaskakających wyborów przeciążeń — warto o tym pamiętać przy projektowaniu klas.
* **Narrowing conversions** są zabronione w kontekście list inicjalizacyjnych (np. `double` → `int` bez jawnego rzutowania), co pomaga wykrywać potencjalne błędy utraty informacji już na etapie kompilacji.
* Zwracanie `{ ... }` bez jawnego typu (jak w `return { "foo", 42 };`) działa, ponieważ kompilator wie, jaki typ ma zostać zwrócony i dopasowuje listę do konstruktora docelowego typu.

***

#### Wnioskowanie typów (Type inference)

W C++03 (i w języku C) każda zmienna musiała mieć **jawnie zapisany typ**. Bywało to problematyczne, szczególnie gdy:

* typ był bardzo złożony (np. tworzony przez szablony),
* typ zwracany przez funkcję był trudny do zapisania,
* używano metaprogramowania szablonowego.

C++11 łagodzi ten problem na dwa sposoby:

* poprzez słowo kluczowe **`auto`**,
* poprzez słowo kluczowe **`decltype`**.

##### `auto`

`auto` pozwala kompilatorowi **wywnioskować typ zmiennej z inicjalizatora**:

```cpp
auto jakisWywolywalnyTyp = std::bind(&jakasFunkcja, _2, _1, jakisObiekt);
// typ jest bardzo złożony — kompilator go zna, ale człowiek nie musi

auto innaZmienna = 5; // typ to int
```

Typ `jakisWywolywalnyTyp` jest dokładnie tym, co zwraca odpowiednia instancja `std::bind` dla podanych argumentów. Kompilator zna ten typ bez problemu, ale użytkownik nie musi.

**Uwaga dla początkującego**

> `auto` **nie oznacza „dowolnego typu”**, oznacza: **„kompilator sam wpisze właściwy typ”**.

**Uwaga historyczna**

> W języku **B** (poprzedniku C), w C oraz w C++03 słowo `auto` oznaczało _zmienną automatyczną_ (lokalną) — było to praktycznie nieużywane słowo kluczowe. C++11 **zmienia jego znaczenie** — teraz służy do _wnioskowania typu_.

###### Uzupełnienie (C++17): nowe reguły dedukcji `auto` z listy inicjalizacyjnej

W C++11/14 zapis:

```cpp
auto x = {1, 2, 3};
```

dedukowało typ `std::initializer_list<int>`, co było zaskakujące i prowadziło do błędów. C++17 rozdziela dwa przypadki:

```cpp
auto a = {1, 2, 3};  // nadal std::initializer_list<int>
auto b{1};           // teraz int (nie initializer_list<int>)
auto c{1, 2};        // błąd kompilacji — niedozwolone od C++17
```

Czyli `auto x{val}` od C++17 dedukuje typ bezpośrednio jak `val`, a nie jako listę jednoelementową.

###### Uzupełnienie (C++23): `auto(x)` i `auto{x}` — jawna kopia (decay-copy)

C++23 pozwala zapisać `auto(x)` lub `auto{x}` jako **wyrażenie tworzące kopię** wartości `x` (typ wynikowy jest taki, jak dla `auto`, czyli bez referencji i bez `const`; tablice i funkcje zamieniają się na wskaźniki). Wynik jest wartością tymczasową (prvalue).

Najczęstsze zastosowanie: przekazanie do funkcji **kopii** elementu, który ta funkcja może zmienić albo usunąć:

```cpp
#include <vector>   // std::erase

std::vector<int> v = { 1, 2, 1, 3 };

// Błąd logiczny: v.front() zwraca referencję do elementu wewnątrz v.
// Podczas usuwania element ten zostaje nadpisany, więc porównujemy z już zmienioną wartością.
std::erase(v, v.front());

// Poprawnie: auto(...) tworzy kopię wartości, zanim algorytm zacznie usuwać elementy.
std::erase(v, auto(v.front()));
```

Wcześniej trzeba było pisać zdecydowanie dłuższe `static_cast<std::decay_t<decltype(v.front())>>(v.front())` albo tworzyć osobną zmienną pomocniczą.

***

##### `decltype`

`decltype(expr)` zwraca **dokładny typ wyrażenia**:

```cpp
int jakasLiczba;
decltype(jakasLiczba) innaLiczba = 5; // typ to int
```

`decltype` jest szczególnie przydatne, gdy:

* typ jest trudny do zapisania,
* używamy przeciążonych operatorów,
* pracujemy z typami specjalizowanymi,
* pracujemy z szablonami,
* chcemy pobrać typ zmiennej, pola lub wyrażenia bez zgadywania.

***

##### `auto` i `decltype` mogą dawać różne typy

Poniższy przykład pokazuje różnicę między typem wywnioskowanym przez `auto`, a typem zwróconym przez `decltype`:

```cpp
#include <vector>

using std::vector;

int main()
{
    const vector<int> wektor(1);

    auto a = wektor[0];        // a ma typ int (kopiowanie wartości)
    decltype(wektor[0]) b = 1; // b ma typ const int& (operator[] zwraca referencję)

    auto c = 0;                // c ma typ int
    auto d = c;                // d ma typ int

    decltype(c) e;             // e ma typ int (typ zmiennej c)
    decltype((c)) f = c;       // f ma typ int& (nawiasy → lvalue → referencja)

    decltype(0) g;             // g ma typ int (0 to rvalue)
}
```

**Dodatkowa uwaga**

Im bardziej zagnieżdżone są kontenery (`vector<map<string, vector<...>>>`), tym większą różnicę robi `auto`. W C++03 często stosowano `typedef`, aby skrócić kod — `auto` eliminuje tę potrzebę.

Komentarz dla początkującego:

* `decltype(x)` → typ zmiennej `x`
* `decltype((x))` → **zawsze referencja**, bo `(x)` jest lvalue (to jedna z najczęstszych pułapek!)

***

_Zobacz też:_

* **Czy `decltype` zastąpiło `typeof`?**

***

##### `auto` w pętlach

Zamiast długiego:

```cpp
for (std::vector<int>::const_iterator iterator = mojWektor.cbegin();
     iterator != mojWektor.cend();
     ++iterator)
{
}
```

można napisać:

```cpp
for (auto iterator = mojWektor.cbegin(); iterator != mojWektor.cend(); ++iterator)
{
}
```

A najczęściej stosowana i najczytelniejsza forma (od C++11):

```cpp
for (const auto& element : mojWektor) // pętla po zakresie (range-based for)
{
    // element jest referencją do elementu kontenera
}
```

***

##### (C++14): dedukcja typu zwracanego funkcji

C++11 pozwalał na dedukcję typu zwracanego jedynie w **funkcjach lambda**, i to tylko wtedy, gdy ciało lambdy składało się z pojedynczego wyrażenia `return expression;`. C++14 rozszerza tę możliwość na **wszystkie funkcje**, niezależnie od tego, czy są to lambdy, funkcje wolnostojące, metody klas czy funkcje szablonowe.

Aby włączyć dedukcję typu zwracanego, funkcja musi być zadeklarowana z użyciem `auto` jako typu zwracanego, **bez trailing return type**:

```cpp
auto policz(); // typ zwracany zostanie wywnioskowany z definicji
```

Typ zwracany jest określany na podstawie wszystkich instrukcji `return` w definicji funkcji. Jeśli funkcja zawiera wiele instrukcji `return`, **wszystkie muszą zwracać ten sam typ** — w przeciwnym razie kompilacja zakończy się błędem.

Funkcje z dedukcją typu zwracanego mogą mieć deklaracje wstępne, ale **nie mogą być używane przed definicją**, ponieważ kompilator musi znać wszystkie instrukcje `return`, aby ustalić typ.

Dedukcja działa również w funkcjach rekurencyjnych, ale z ograniczeniem: **pierwsze wywołanie rekurencyjne musi nastąpić po instrukcji `return`, która pozwala ustalić typ zwracany.**

Przykład poprawny:

```cpp
auto poprawna(int i)
{
    if (i == 1)
        return i; // typ zwracany: int

    return poprawna(i - 1) + i; // dopiero teraz można wywołać rekurencyjnie
}
```

Przykład błędny:

```cpp
auto bledna(int i)
{
    if (i != 1)
        return bledna(i - 1) + i; // za wcześnie — typ zwracany nie został jeszcze ustalony

    return i;
}
```

Dedukcja typu zwracanego funkcji w C++14 stanowi fundament późniejszych rozszerzeń, takich jak `decltype(auto)` oraz dedukcja typu zwracanego w kontekstach constexpr.

***

##### (C++14): `decltype(auto)` i alternatywna dedukcja typu

C++11 wprowadził dwa mechanizmy dedukcji typu:

* `auto` — tworzy zmienną o typie wywnioskowanym z wyrażenia, ale **zawsze usuwa referencje** (zachowuje się jak `std::decay`).
* `decltype` — oblicza typ wyrażenia zgodnie z jego kategorią wartości (l‑wartość, r‑wartość), dzięki czemu może zwrócić typ referencyjny.

Przykład różnic:

```cpp
int i;
int&& f();

auto x3a = i;            // typ: int
decltype(i) x3d = i;     // typ: int

auto x4a = (i);          // typ: int
decltype((i)) x4d = (i); // typ: int&

auto x5a = f();          // typ: int
decltype(f()) x5d = f(); // typ: int&&
```

C++14 dodaje nową konstrukcję:

**`decltype(auto)`**

Pozwala ona użyć reguł `decltype` w deklaracjach `auto`. Oznacza to, że typ jest dedukowany **dokładnie tak**, jak zrobiłby to `decltype(expr)`.

Przykłady:

```cpp
int i = 10;
int& ref = i;

auto a = ref;           // typ: int  (kopiowanie)
decltype(auto) b = ref; // typ: int& (zachowanie referencji)
```

`decltype(auto)` może być również użyte jako **typ zwracany funkcji**, co pozwala zachować referencje i kwalifikatory:

```cpp
decltype(auto) zwroc(int& x)
{
    return (x); // zwraca int&
}
```

W przeciwieństwie do zwykłego `auto`, które zawsze zwraca typ niereferencyjny, `decltype(auto)` umożliwia precyzyjne odwzorowanie typu wyrażenia, w tym:

* referencji l‑wartości (`T&`),
* referencji r‑wartości (`T&&`),
* kwalifikatorów `const` i `volatile`.

> **Uwaga:** nawiasy w `return (x);` mają tu duże znaczenie. W funkcji zwracającej `decltype(auto)` zapis `return (x);` dla zmiennej **lokalnej** zwraca referencję do obiektu, który przestaje istnieć po wyjściu z funkcji (zwisająca referencja). Zapis `return x;` zwróciłby kopię.

Mechanizm ten jest szczególnie przydatny w szablonach oraz funkcjach przekazujących argumenty dalej (perfect forwarding).

***

#### Pętla po zakresie (range-based `for`)

C++11 rozszerza składnię instrukcji `for`, aby umożliwić łatwe iterowanie po zakresie elementów.

```cpp
int a[5] = { 1, 2, 3, 4, 5 };

// podwajamy wartość każdego elementu tablicy
for (int& x : a)
{
    x *= 2;
}

// to samo, ale z użyciem auto (wnioskowanie typu)
for (auto& x : a)
{
    x *= 2;
}
```

Ta forma `for`, nazywana **range-based for** (**pętla po zakresie**), iteruje po każdym elemencie:

* tablic C‑stylowych (o znanym rozmiarze w czasie kompilacji),
* list inicjalizacyjnych,
* dowolnego typu, który ma funkcje `begin()` i `end()` zwracające iteratory.

Wszystkie kontenery standardowej biblioteki (`std::vector`, `std::array`, `std::list`, itd.) działają z tą pętlą.

##### Uzupełnienie (C++20): inicjalizator w pętli po zakresie

C++20 pozwala umieścić inicjalizator bezpośrednio w pętli `for` po zakresie, analogicznie do inicjalizatorów w `if` i `switch` z C++17:

```cpp
for (auto kontener = pobierzKontener(); auto& element : kontener)
{
    std::cout << element << "\n";
}
```

Zmienna zadeklarowana w inicjalizatorze żyje przez cały czas trwania pętli i nie jest widoczna poza nią. Przydatne gdy chcemy uniknąć tworzenia zmiennej pomocniczej w zewnętrznym zakresie.

##### Uzupełnienie (C++23): czas życia obiektów tymczasowych w pętli po zakresie

Przed C++23 pętla po zakresie miała znaną pułapkę: tymczasowe obiekty powstałe w wyrażeniu zakresu były niszczone **przed rozpoczęciem pętli**, jeśli nie były bezpośrednio związane z referencją:

```cpp
struct Pudelko
{
    std::vector<int> dane;

    const std::vector<int>& pobierz() const
    {
        return dane;
    }
};

Pudelko stworz();

for (int x : stworz().pobierz())   // C++20: niezdefiniowane zachowanie
{                                  // (tymczasowy Pudelko zniszczony, a pętla działa na zwisającej referencji)
    std::cout << x << "\n";        // C++23: poprawne
}
```

C++23 (P2718R0) przedłuża życie **wszystkich** obiektów tymczasowych z wyrażenia zakresu do końca pętli. Ten sam kod, który wcześniej był błędem trudnym do wykrycia, teraz działa poprawnie.

***

#### Funkcje lambda

C++11 wprowadza możliwość tworzenia **funkcji anonimowych** (_lambda functions_ — funkcje lambda).

Przykład:

```cpp
[](int x, int y) -> int
{
    return x + y;
};
```

* `-> int` określa typ zwracany (można go pominąć, jeśli wszystkie `return` zwracają ten sam typ).
* Lambda może być **domknięciem** (_closure_ — funkcja zapamiętująca zmienne z otoczenia).

To bardzo przydatne w programowaniu funkcyjnym, algorytmach STL i callbackach.

Przykład użycia z algorytmem standardowym — sortowanie malejąco:

```cpp
std::vector<int> liczby = { 5, 2, 9, 1 };

// Trzeci argument to lambda porównująca dwa elementy. Przed C++11 trzeba było pisać osobną funkcję lub funktor.
std::sort(liczby.begin(), liczby.end(), [](int a, int b) { return a > b; });
// liczby == { 9, 5, 2, 1 }
```

##### Przechwytywanie zmiennych (lista przechwytywania)

Nawiasy kwadratowe na początku lambdy (`[]`) to **lista przechwytywania** (_capture list_). Określa ona, które zmienne z otoczenia lambda może używać w swoim ciele:

* `[]` — lambda nie używa żadnych zmiennych z otoczenia,
* `[x]` — przechwycenie **kopii** zmiennej `x` (przez wartość),
* `[&x]` — przechwycenie **referencji** do `x` (lambda widzi i może zmieniać oryginał),
* `[=]` — kopie wszystkich używanych zmiennych,
* `[&]` — referencje do wszystkich używanych zmiennych,
* `[=, &x]` i `[&, x]` — domyślny sposób plus wyjątek dla wybranej zmiennej.

```cpp
int mnoznik = 3;
int licznik = 0;

auto pomnoz  = [mnoznik](int x) { return x * mnoznik; };   // kopia zmiennej mnoznik
auto zwieksz = [&licznik]() { ++licznik; };                // referencja do zmiennej licznik

mnoznik = 10;                  // nie wpływa na lambdę — ma własną kopię z chwili utworzenia
int wynik = pomnoz(5);         // 15
zwieksz();
zwieksz();                     // licznik == 2
```

Dwie ważne zasady:

* kopia przechwycona przez wartość jest domyślnie **tylko do odczytu** — aby zmienić swoją kopię, lambda musi być oznaczona `mutable` (`[licznik]() mutable { ++licznik; }`; zmienia się wtedy tylko kopia),
* lambda z przechwyconą **referencją** nie może przeżyć zmiennej, do której się odwołuje — jeśli zmienna zostanie zniszczona, lambda będzie używać nieprawidłowej referencji.

##### (C++14): lambdy generyczne (generic lambdas)

W C++11 parametry funkcji lambda musiały mieć **konkretne typy** — nie można było używać `auto`. C++14 wprowadza **lambdy generyczne**, pozwalając deklarować parametry lambdy z użyciem `auto`, co czyni lambdę funkcjonalnie odpowiednikiem szablonu.

Przykład:

```cpp
auto lambda = [](auto x, auto y) -> auto
{
    return x + y;
};
```

Taka lambda może być wywoływana z argumentami różnych typów:

```cpp
auto a = lambda(2, 3);                 // int
auto b = lambda(1.5, 2.5);             // double
auto c = lambda(std::string("a"), "b"); // std::string
```

Lambdy generyczne stosują **reguły dedukcji szablonów**, co oznacza, że ich działanie jest równoważne funktorowi z szablonowym `operator()`:

```cpp
struct
{
    template <typename T, typename U>
    auto operator()(T x, U y) const
    {
        return x + y;
    }
} lambda {};
```

Lambdy generyczne są więc w praktyce **szablonowymi funktorami zapisanymi w postaci lambdy**, co znacząco zwiększa ich elastyczność i przydatność w kodzie generycznym.

###### Uzupełnienie (C++20): jawna lista parametrów szablonu w lambdzie

C++14 dodał lambdy generyczne (`auto`), ale nie pozwalał jawnie nazwać typu ani ograniczyć go konceptem. C++20 umożliwia podanie pełnej listy parametrów szablonu:

```cpp
// C++14: auto — typ nie ma nazwy (w ciele można go uzyskać tylko przez decltype(x))
auto f = [](auto x) { return x * 2; };

// C++20: jawna lista — typ T dostępny z nazwy
auto g = []<typename T>(T x) { return x * 2; };

// Przydatne gdy potrzebujemy T wewnątrz ciała:
auto wypisz = []<typename T>(const std::vector<T>& v)
{
    for (const T& elem : v)
        std::cout << elem << " ";
};

// Można też ograniczyć konceptem:
auto suma = []<std::integral T>(T a, T b) { return a + b; };
```

***

##### (C++14): wyrażenia przechwytywania (lambda capture expressions)

W C++11 lambda może przechwytywać zmienne z otaczającego zakresu **przez wartość** lub **przez referencję**. Powoduje to jednak ograniczenie: **przechwytywanie przez wartość nie pozwala na przechwytywanie typów przenoszalnych (move‑only), takich jak `std::unique_ptr`.**

C++14 wprowadza **wyrażenia przechwytywania**, które pozwalają inicjalizować przechwycone pola lambdy **dowolnym wyrażeniem**, a nie tylko nazwą zmiennej z zewnętrznego zakresu.

Przykład prostego przechwytywania z inicjalizatorem:

```cpp
auto lambda = [wartosc = 1]() -> int
{
    return wartosc;
};
```

Lambda zwraca `1`, ponieważ `wartosc` została zainicjalizowana wartością `1`. Typ `wartosc` jest dedukowany tak, jak przy użyciu `auto`.

Wyrażenia przechwytywania umożliwiają również **przechwytywanie przez przeniesienie**:

```cpp
using std::unique_ptr;

unique_ptr<int> wskaznik(new int(10));

auto lambda = [wartosc = std::move(wskaznik)]() -> int
{
    return *wartosc;
};
```

Dzięki temu:

* można przechwytywać obiekty **move‑only**,
* można tworzyć **własne pola lambdy**, nawet jeśli nie istnieją w zewnętrznym zakresie,
* przechwytywanie staje się bardziej elastyczne i przypomina inicjalizację pól w konstruktorze.

Mechanizm ten jest kluczowy dla nowoczesnego stylu programowania funkcyjnego w C++ i stanowi fundament dla późniejszych rozszerzeń lambd.

###### Uzupełnienie (C++17): przechwytywanie `*this` przez wartość

W C++11/14 lambda mogła przechwycić `this` (wskaźnik do obiektu), ale nie mogła przechwycić **kopii całego obiektu**. Przy pracy asynchronicznej było to ryzykowne — jeśli obiekt został zniszczony przed wykonaniem lambdy, wskaźnik `this` stawał się nieprawidłowy.

C++17 dodaje składnię `[*this]`, która przechwytuje **kopię całego obiektu**:

```cpp
struct Zadanie
{
    int wartosc = 42;

    auto przygotuj()
    {
        return [*this]()     // kopia całego obiektu Zadanie
        {
            return wartosc;  // bezpieczne — używa kopii, nie wskaźnika
        };
    }
};

Zadanie z;
auto lambda = z.przygotuj();
// z może być zniszczone — lambda nadal działa poprawnie
```

Przed C++17 jedynym sposobem było ręczne kopiowanie potrzebnych pól przez wyrażenia przechwytywania (`[wartosc = this->wartosc]`).

***

###### Uzupełnienie (C++20): `[=, this]` — jawne przechwytywanie `this` przy `[=]`

W C++17 i wcześniej zapis `[=]` niejawnie przechwytywał `this` przez wskaźnik, co było zaskakujące — programista mógł myśleć, że wszystko jest przechwycone przez wartość, podczas gdy `this` nadal było wskaźnikiem.

C++20 oznacza niejawne przechwytywanie `this` przez `[=]` jako **przestarzałe** (kod nadal się kompiluje, ale kompilator może ostrzegać). Jeśli potrzebujemy zarówno domyślnego przechwytywania przez wartość, jak i `this`, warto napisać to jawnie:

```cpp
// C++17: [=] niejawnie przechwytywał też this — dozwolone, ale mylące
// C++20: [=] bez this — nadal niejawnie przechwytuje this, ale jest to przestarzałe (ostrzeżenie)
// C++20: [=, this] — jawne przechwycenie this przez wskaźnik
// C++20: [=, *this] — jawne przechwycenie kopii obiektu (jak w C++17)

struct Zadanie
{
    int wartosc = 42;

    auto przygotuj()
    {
        return [=, this]() { return wartosc; }; // C++20: jawne
    }
};
```

##### Uzupełnienie (C++23): drobne zmiany w lambdach

C++23 wprowadza kilka drobnych udogodnień:

* **Nawiasy `()` są opcjonalne**, gdy lambda nie ma parametrów — także wtedy, gdy występują `mutable`, `constexpr`, `noexcept` lub typ zwracany:

```cpp
auto a = [] { return 1; };                  // to było dozwolone już wcześniej
auto b = [licznik = 0] mutable { return ++licznik; };   // C++23: bez ()
auto c = [] -> int { return 42; };          // C++23: bez ()
```

* **Atrybuty na operatorze wywołania** — atrybut zapisany przed listą parametrów dotyczy samego `operator()`, a nie jego typu:

```cpp
auto d = [] [[nodiscard]] () { return 1; };   // wynik wywołania d() nie powinien być ignorowany
```

* **Lambdy `static`** — lambda bez przechwyceń może mieć statyczny `operator()`, co ułatwia jej przekazywanie jako zwykłej funkcji bez dodatkowego wskaźnika `this`:

```cpp
auto e = [](int x) static { return x * 2; };
```

* **Widoczność przechwyceń w typie zwracanym** — przechwycone nazwy są widoczne w typie zwracanym po `->`:

```cpp
double x = 1.0;
auto f = [x = 1]() -> decltype(x) { return x; };
// C++23: decltype(x) odnosi się do przechwyconego x (typ int).
// Wcześniej: decltype(x) odnosiło się do zewnętrznego x (typ double).
```

Ostatnia zmiana jest rzadko zauważalna w praktyce, ale warto o niej wiedzieć przy bardziej złożonych typach zwracanych.

***

#### Alternatywna składnia funkcji (trailing return type — typ zwracany po parametrze)

Składnia deklaracji funkcji odziedziczona z języka C była wystarczająca dla C, ale w C++ zaczęła być problematyczna — szczególnie przy szablonach.

W C++03 taki kod jest niepoprawny:

```cpp
template <class L, class R>
Wynik dodaj(const L& lewy, const R& prawy)
{
    return lewy + prawy; // Wynik powinien być typem wyniku lewy + prawy
}
```

Nawet z `decltype` w C++11 nie da się tego zapisać w klasycznej formie:

```cpp
// Niepoprawne w C++11
template <class L, class R>
decltype(lewy + prawy) dodaj(const L& lewy, const R& prawy)
{
    return lewy + prawy;
}
```

Dlaczego? Bo `lewy` i `prawy` **nie istnieją jeszcze** w momencie, gdy parser czyta nagłówek funkcji.

##### Trailing return type (typ zwracany po parametrze)

C++11 wprowadza nową składnię:

```cpp
template <class L, class R>
auto dodaj(const L& lewy, const R& prawy) -> decltype(lewy + prawy)
{
    return lewy + prawy;
}
```

Tutaj:

* `auto` jest tylko częścią składni (nie oznacza wnioskowania typu),
* `decltype(lewy + prawy)` może używać parametrów, bo są już znane parserowi.

***

##### Zwykłe funkcje też mogą używać tej składni

```cpp
struct JakasStruktura
{
    auto dodaj(int x, int y) -> int
    {
        return x + y;
    }
};
```

***

##### C++14 upraszcza to jeszcze bardziej

Od C++14 można pominąć trailing return type:

```cpp
template <class L, class R>
auto dodaj(const L& lewy, const R& prawy)
{
    return lewy + prawy; // kompilator sam wywnioskuje typ
}
```

To działa, jeśli typ zwracany można jednoznacznie ustalić.

***

#### Ulepszenia konstrukcji obiektów

W C++03 konstruktor klasy **nie mógł wywołać innego konstruktora tej samej klasy**. Każdy konstruktor musiał samodzielnie inicjalizować wszystkie pola albo wywoływać wspólną funkcję składową:

```cpp
class LiczbaCalkowita
{
private:
    int wartosc;

    // Wspólna funkcja pomocnicza używana przez oba konstruktory.
    // W C++03 konstruktor NIE mógł wywołać innego konstruktora tej samej klasy,
    // więc wszystkie wspólne operacje inicjalizacyjne trzeba było umieszczać
    // w osobnej funkcji składowej.
    void ustawWartosc(int liczba)
    {
        wartosc = liczba;
    }

public:
    // Konstruktor przyjmujący wartość początkową.
    // Musi samodzielnie wywołać funkcję ustawWartosc(),
    // ponieważ w C++03 nie można było delegować do innego konstruktora.
    LiczbaCalkowita(int liczba)
    {
        ustawWartosc(liczba);
    }

    // Konstruktor domyślny.
    // Również musi samodzielnie wywołać funkcję ustawWartosc(),
    // mimo że logika jest taka sama jak w konstruktorze powyżej.
    // W C++11 można by napisać: LiczbaCalkowita() : LiczbaCalkowita(42) {}
    // ale w C++03 było to niedozwolone.
    LiczbaCalkowita()
    {
        ustawWartosc(42);
    }
};
```

Dodatkowe ograniczenia C++03:

* konstruktory klas bazowych **nie były dziedziczone**,
* każda klasa pochodna musiała pisać własne konstruktory, nawet jeśli konstruktor bazowy był idealny,
* **pól niestatycznych nie można było inicjalizować przy deklaracji**, tylko w konstruktorze.

C++11 rozwiązuje wszystkie te problemy.

##### Delegowanie konstruktorów (konstruktor wywołujący inny konstruktor)

C++11 pozwala, aby konstruktor wywołał inny konstruktor tej samej klasy. Nazywa się to **delegowaniem konstruktora** (constructor delegation).

Delegowanie było wcześniej stosowane w innych językach, takich jak **Java** czy **Objective‑C**.

Przykład:

```cpp
class LiczbaCalkowita
{
private:
    int wartosc;

public:
    LiczbaCalkowita(int liczba)
        : wartosc(liczba)
    {
    }

    LiczbaCalkowita()
        : LiczbaCalkowita(42) // delegowanie do innego konstruktora
    {
    }
};
```

W tym przypadku ten sam efekt można by osiągnąć, używając parametru domyślnego. Jednak delegowanie ma ważną zaletę: **domyślna wartość (np. 42) znajduje się w implementacji, a nie w interfejsie**. To ułatwia utrzymanie bibliotek — zmiana wartości domyślnej nie wymaga rekompilacji kodu użytkownika.

**Uwaga dla początkującego:** W C++03 obiekt uznawano za skonstruowany dopiero po zakończeniu działania konstruktora. W C++11 obiekt uznaje się za skonstruowany, gdy **jakikolwiek konstruktor** zakończy działanie. Ponieważ delegowanie pozwala wykonać kilka konstruktorów po kolei, oznacza to, że konstruktor delegujący działa już na **w pełni skonstruowanym obiekcie**.

Konstruktory klas pochodnych wykonują się **dopiero po zakończeniu całego delegowania** w klasach bazowych.

Konstruktor delegujący nie może jednocześnie inicjalizować pól na własnej liście inicjalizacyjnej — wszystkie pola inicjalizuje konstruktor, do którego deleguje.

***

##### Dziedziczenie konstruktorów

C++11 pozwala klasie pochodnej **odziedziczyć wszystkie konstruktory** klasy bazowej.

```cpp
class KlasaBazowa
{
public:
    KlasaBazowa(int wartosc);
};

class KlasaPochodna : public KlasaBazowa
{
public:
    using KlasaBazowa::KlasaBazowa; // dziedziczenie konstruktorów
};
```

Ograniczenia:

* to mechanizm **„wszystko albo nic”** — dziedziczymy wszystkie konstruktory bazowe,
* konstruktory domyślny, kopiujący i przenoszący **nie są dziedziczone**,
* jeśli konstruktor klasy pochodnej ma taką samą sygnaturę, to **zacienia** konstruktor bazowy,
* przy wielodziedziczeniu nie można dziedziczyć konstruktorów z dwóch klas, jeśli mają identyczne sygnatury (problem diamentu).

***

##### Inicjalizacja pól przy deklaracji (in‑class member initializers)

C++11 pozwala inicjalizować pola **bezpośrednio w miejscu deklaracji**:

```cpp
class LiczbaCalkowita
{
private:
    int wartosc = 5; // inicjalizacja domyślna

public:
    LiczbaCalkowita()
    {
    }

    // konstruktor jawny 'explicit'
    explicit LiczbaCalkowita(int wartoscParam)
        : wartosc(wartoscParam) // nadpisanie wartości domyślnej
    {
    }
};
```

Zasady:

* jeśli konstruktor **nie** inicjalizuje pola, używana jest wartość domyślna,
* jeśli konstruktor inicjalizuje pole, wartość domyślna jest ignorowana.

Można używać:

* przypisania (`int wartosc = 5;`),
* nawiasów klamrowych, czyli jednolitej inicjalizacji (`int wartosc{5};`).

Nie wolno natomiast użyć nawiasów okrągłych (`int wartosc(5);`) — taki zapis wyglądałby jak deklaracja funkcji.

***

##### (C++14): inicjalizacja agregatów z polami posiadającymi wartości domyślne

C++11 wprowadził możliwość nadawania polom wartości domyślnych bezpośrednio w klasie (tzw. _in‑class member initializers_). Jednocześnie zmieniono definicję agregatu tak, aby **każda klasa posiadająca takie inicjalizatory przestawała być agregatem**. W efekcie nie można było używać inicjalizacji agregatowej (`{ ... }`) dla takich typów.

C++14 **luzuje to ograniczenie**: klasy posiadające domyślne inicjalizatory pól **mogą ponownie być agregatami**, o ile spełniają pozostałe warunki agregatu.

Jeśli lista inicjalizacyjna nie dostarcza wartości dla danego pola, używany jest jego inicjalizator domyślny:

```cpp
struct Punkt
{
    int x = 1;
    int y = 2;
};

// Od C++14: dozwolone
Punkt p1{ };      // p1.x = 1, p1.y = 2
Punkt p2{ 10 };   // p2.x = 10, p2.y = 2
Punkt p3{ 10, 20 }; // p3.x = 10, p3.y = 20
```

Zasady szablonów i specjalizacji pozostają bez zmian — agregatowość zależy wyłącznie od cech typu, nie od tego, czy jest szablonem.

Mechanizm ten przywraca spójność między inicjalizacją agregatową a inicjalizatorami pól, czyniąc kod bardziej przewidywalnym i wygodnym.

***

#### Jawne nadpisania (`override`) i ostateczne (`final`)

W C++03 łatwo było **przez pomyłkę stworzyć nową funkcję wirtualną**, zamiast nadpisać istniejącą.

Przykład błędu:

```cpp
struct KlasaBazowa
{
    virtual void wykonajOperacje(float wartosc);
};

struct KlasaPochodna : public KlasaBazowa
{
    virtual void wykonajOperacje(int wartosc); // to NIE jest nadpisanie!
};
```

Ponieważ sygnatura jest inna, powstaje **nowa** funkcja wirtualna. To częsty błąd, szczególnie gdy ktoś modyfikuje klasę bazową i nie zauważa zmiany sygnatury.

##### `override` — wymuszenie poprawnego nadpisania

C++11 wprowadza słowo kluczowe (a właściwie _identyfikator o specjalnym znaczeniu_) `override`:

```cpp
struct KlasaBazowa
{
    virtual void wykonajOperacje(float wartosc);
};

struct KlasaPochodna : public KlasaBazowa
{
    virtual void wykonajOperacje(int wartosc) override; // błąd — nie nadpisuje funkcji bazowej
};
```

Jeśli metoda **nie nadpisuje** żadnej metody z klasy bazowej, kompilator zgłosi błąd.

To chroni przed literówkami, pomyłkami w typach parametrów i przypadkowym tworzeniem nowych funkcji wirtualnych.

***

##### `final` — zakaz dziedziczenia lub nadpisywania

C++11 pozwala:

* oznaczyć klasę jako **niedziedziczącą** (`final`),
* oznaczyć metodę jako **nienadpisywalną** (`final`).

Przykład klasy `final`:

```cpp
struct KlasaBazowa final
{
    // ...
};

// błąd — nie można dziedziczyć po klasie oznaczonej final
struct KlasaPochodna : public KlasaBazowa
{
};
```

Przykład metody `final`:

```cpp
struct KlasaBazowa
{
    virtual void wykonajOperacje() final; // metoda wirtualna oznaczona jako final — nie wolno jej nadpisywać
};

struct KlasaPochodna : public KlasaBazowa
{
    void wykonajOperacje(); // błąd: metoda KlasaBazowa::wykonajOperacje została oznaczona jako final
};
```

W tym przykładzie deklaracja:

```cpp
virtual void wykonajOperacje() final;
```

tworzy nową metodę wirtualną, ale jednocześnie **zabrania klasom pochodnym jej nadpisywania**. Dodatkowo oznaczenie `final` sprawia, że **żadna klasa pochodna nie może zdefiniować metody o tej samej nazwie i tej samej liście parametrów** — nawet jeśli nie próbowałaby jej „tylko” ukryć lub zdefiniować jako nowej metody. Dzieje się tak dlatego, że taka deklaracja byłaby traktowana jako próba nadpisania — a to jest zabronione.

***

##### `override` i `final` — ważna uwaga

Ani `override`, ani `final` **nie są słowami kluczowymi języka C++**. Technicznie są to **identyfikatory o specjalnym znaczeniu** (_identifiers with special meaning_; w standardzie nazywane _virt-specifiers_ — specyfikatorami wirtualnymi). Nie mają nic wspólnego z atrybutami zapisywanymi w `[[...]]`.

Oznacza to, że:

* zyskują specjalne znaczenie **tylko w konkretnym miejscu**, czyli:

  * po liście parametrów funkcji (i ewentualnych kwalifikatorach, np. `const`),
  * ale **przed** `= 0`, `= default`, `= delete` lub ciałem funkcji;

* **nie zmieniają typu funkcji**,

* **nie tworzą nowych identyfikatorów**,

* **nie wpływają na przeciążanie funkcji** — jedynie informują kompilator o zamiarze programisty.

***

##### Ostatnia ważna rzecz

Poza kontekstem deklaracji funkcji `override` i `final` **mogą być używane jako zwykłe identyfikatory**, np.:

```cpp
int final = 10; // poprawne, choć to bardzo zły pomysł
```

Kompilator nada im specjalne znaczenie **tylko wtedy**, gdy pojawią się w miejscu, gdzie mogą pełnić rolę specyfikatora wirtualnego (po liście parametrów funkcji składowej).

***

#### Stała pustego wskaźnika i jej typ (null pointer constant and type)

W tym fragmencie, gdy pojawia się zapis „`0`”, oznacza on:

> „stałe wyrażenie o wartości `0` i typie `int`”.

W praktyce taka stała może mieć dowolny typ całkowitoliczbowy.

Od początku istnienia języka C (1972) stała `0` pełniła **podwójną rolę**:

* była liczbą całkowitą,

* była **stałą pustego wskaźnika** (null pointer constant — wartość reprezentująca „brak adresu”).

W języku C problem ten łagodzono makrem `NULL`, które zwykle rozwijało się do:

* `((void*)0)` albo

* `0`.

W C++ nie wolno niejawnie konwertować `void*` do innych typów wskaźnikowych, więc rzutowanie `0` na `void*` **nie daje żadnej korzyści**. W efekcie w C++ jedyną poprawną stałą pustego wskaźnika był **sam** `0`.

To prowadziło do problemów z przeciążaniem funkcji:

```cpp
void foo(char*);
void foo(int);
```

Jeśli `NULL` jest zdefiniowane jako `0` (co w C++ jest normą), to:

```cpp
foo(NULL); // zwykle wywoła foo(int) (niektóre kompilatory, np. GCC, zgłoszą niejednoznaczność) — to prawie na pewno błąd
```

##### `nullptr` — nowe, jednoznaczne źródło pustego wskaźnika

C++11 wprowadza nową stałą pustego wskaźnika: `nullptr`.

* ma typ `nullptr_t`,

* konwertuje się niejawnie i porównuje do **dowolnego typu wskaźnikowego**,

* konwertuje się niejawnie i porównuje do **wskaźnika do składowej** (pointer‑to‑member),

* **nie** konwertuje się ani nie porównuje do typów całkowitych (poza `bool`).

`nullptr` konwertuje się do `bool` (wynik to `false`, tak samo jak dla zwykłych wskaźników), ale **tylko przy inicjalizacji bezpośredniej** — np. `bool b(nullptr);` lub `static_cast<bool>(nullptr)`. Zapis kopiujący `bool b = nullptr;` jest błędem.

**Uwaga historyczna:** Pierwotnie planowano, że r‑value typu `nullptr_t` **nie** będzie konwertowalne do `bool`. Jednak grupa robocza uznała, że taka konwersja jest pożądana dla spójności z zachowaniem zwykłych wskaźników. Zmiana została jednogłośnie przyjęta w czerwcu 2008 roku. Później (poprawka CWG 1423) konwersję ograniczono do inicjalizacji bezpośredniej, aby uniknąć niezamierzonych konwersji.

**Uwaga dodatkowa:** Podobna propozycja została przyjęta również do standardu **C23**.

Dla kompatybilności wstecznej `0` nadal jest poprawną stałą pustego wskaźnika.

Przykłady:

```cpp
char* pc = nullptr; // OK
int* pi = nullptr;  // OK
bool b(nullptr);    // OK (inicjalizacja bezpośrednia). b == false
// bool c = nullptr; // błąd — niejawna konwersja nullptr -> bool jest niedozwolona
int i = nullptr;    // błąd — nullptr nie konwertuje się do int
```

***

##### `nullptr` a przeciążanie funkcji

Dla przeciążeń z poprzedniego przykładu:

```cpp
void foo(char*);
void foo(int);

foo(nullptr);   // wywoła foo(char*): nullptr konwertuje się do wskaźnika, ale nie do int
```

Dodatkowe uwagi:

* gdyby istniało dokładne przeciążenie `foo(std::nullptr_t)`, zostałoby wybrane właśnie ono (dokładne dopasowanie),
* jeśli istnieje kilka przeciążeń z różnymi typami wskaźnikowymi (np. `foo(char*)` i `foo(int*)`), wywołanie `foo(nullptr)` jest **niejednoznaczne** i kończy się błędem kompilacji,
* typ `std::nullptr_t` jest zdefiniowany jako `decltype(nullptr)`.

***

#### Silnie typowane wyliczenia (strongly typed enumerations)

W C++03 typy wyliczeniowe (`enum`) **nie były bezpieczne typowo**:

* enum zachowywał się jak liczba całkowita,
* można było porównywać wartości z różnych enumów,
* można było porównywać wartości enum z liczbami całkowitymi,
* typ bazowy (rozmiar) był zależny od implementacji,
* wszystkie nazwy elementów enum trafiały do **tego samego zakresu**, co oznaczało, że **nie można było mieć dwóch różnych enumów z tymi samymi nazwami elementów**.

C++11 wprowadza nowy rodzaj wyliczeń: **`enum class`** (również `enum struct`, które jest synonimem).

```cpp
enum class KolorKarty
{
    TREFL = 1,
    KIER = 2,
    KARO = 4,
    PIK = 8
};
```

Zalety:

* wartości **nie konwertują się niejawnie do liczb**, więc wyrażenie typu `KolorKarty::PIK == 8` powoduje błąd kompilacji,
* wartości **nie konwertują się** do innych enumów,
* nazwy są umieszczone w zakresie `KolorKarty::`,
* typ bazowy jest zawsze znany (domyślnie `int`).

Można jawnie określić typ bazowy:

```cpp
enum class Kierunek : char
{
    GORA,
    DOL,
    LEWO,
    PRAWO
};
```

##### Stare wyliczenia z nowym zakresem

Można użyć starej składni, ale z określonym typem bazowym:

```cpp
enum Kierunek : char
{
    GORA,
    DOL,
    LEWO,
    PRAWO
};
```

W tym przypadku:

* `Kierunek::GORA` jest poprawne,
* ale dla zgodności wstecznej **`GORA` również istnieje w zakresie zewnętrznym**.

Oznacza to, że enumeratory są dostępne **jednocześnie**:

* w zakresie `Kierunek::`,
* oraz w zakresie otaczającym.

***

##### Deklaracje wstępne enumów

W C++03 nie można było deklarować enumów wstępnie, ponieważ kompilator nie znał ich rozmiaru.

W C++11 można to zrobić, jeśli rozmiar jest znany — jawnie lub domyślnie:

```cpp
enum Enum1;
// Niepoprawne w C++03 i C++11: typ bazowy nie został określony,
// więc kompilator nie zna rozmiaru wyliczenia.

enum Enum2 : unsigned int;
// Poprawne w C++11: typ bazowy został jawnie określony jako unsigned int,
// więc kompilator zna rozmiar wyliczenia i może przyjąć deklarację wstępną.

enum class Enum3;
// Poprawne w C++11: dla enum class domyślnym typem bazowym jest int,
// więc rozmiar jest znany i deklaracja wstępna jest dozwolona.

enum class Enum4 : unsigned int;
// Poprawne w C++11: typ bazowy określony jawnie, więc deklaracja wstępna jest poprawna.

enum Enum2 : unsigned short;
// Niepoprawne w C++11: Enum2 zostało wcześniej zadeklarowane z typem bazowym unsigned int,
// więc nie można później zmienić typu bazowego na unsigned short.
```

***

##### Uzupełnienie (C++20): `using enum` — import elementów wyliczenia do zakresu

W C++11/17 każde odwołanie do elementu `enum class` wymagało pełnej kwalifikacji:

```cpp
enum class Kierunek { Gora, Dol, Lewo, Prawo };

void idz(Kierunek k)
{
    if (k == Kierunek::Gora) { ... }   // za każdym razem pełna kwalifikacja
}
```

C++20 wprowadza `using enum`, które importuje elementy wyliczenia do bieżącego zakresu:

```cpp
void idz(Kierunek k)
{
    using enum Kierunek;
    if (k == Gora) { ... }   // bez kwalifikacji
}
```

Szczególnie przydatne w instrukcjach `switch`:

```cpp
switch (k)
{
    using enum Kierunek;
    case Gora:  /* ... */ break;
    case Dol:   /* ... */ break;
    case Lewo:  /* ... */ break;
    case Prawo: /* ... */ break;
}
```

`using enum` działa zarówno dla `enum class`, jak i zwykłych `enum`.

##### Uzupełnienie (C++23): `std::to_underlying`

Do konwersji elementu wyliczenia na jego typ bazowy trzeba było pisać `static_cast<std::underlying_type_t<Kolor>>(...)`. C++23 dodaje funkcję `std::to_underlying` z nagłówka `<utility>`:

```cpp
#include <cstdint>
#include <utility>   // std::to_underlying

enum class Kolor : std::uint8_t
{
    Czerwony = 1,
    Zielony  = 2
};

auto liczba = std::to_underlying(Kolor::Zielony);   // typ std::uint8_t, wartość 2
// Zamiast: static_cast<std::underlying_type_t<Kolor>>(Kolor::Zielony)
```

Funkcja jest bezpieczniejsza — nie zmieni po cichu wyniku, jeśli ktoś później zmieni typ bazowy wyliczenia. W nagłówku `<type_traits>` pojawiła się też cecha `std::is_scoped_enum_v<T>`, która jest prawdziwa dla wyliczeń z zakresem (`enum class`) i fałszywa dla zwykłych `enum`.

***

#### Podwójny nawias ostry

W C++03 parser zawsze interpretował `>>` jako:

* operator przesunięcia bitowego w prawo, albo
* operator ekstrakcji strumienia (`std::cin >> x`).

To powodowało problemy przy zagnieżdżonych szablonach:

```cpp
vector<vector<int>> v; // w C++03 błąd — parser widzi operator >>
```

**C++11 usprawnia specyfikację parsera** w taki sposób, że wielokrotne nawiasy ostre zamykające (`>>`, `>>>`, itd.) są interpretowane jako zamykanie listy argumentów szablonu — tam, gdzie ma to sens.

Można to obejść, stosując nawiasy okrągłe wokół wyrażeń parametrów, które zawierają operatory binarne `>`, `>=` lub `>>`:

```cpp
using std::vector;

template <bool Test>
class JakisTyp;

vector<JakisTyp<1> 2>> x1;
// Interpretacja:
//   Kompilator widzi JakisTyp<1> → wartość 1 jest traktowana jako true,
//   więc jest to JakisTyp<true>.
//   Następnie parser interpretuje "2 >> x1" jako operator przesunięcia bitowego
//   lub operator ekstrakcji strumienia, co NIE jest poprawną składnią deklaratora.
//   W efekcie cały zapis jest niepoprawny. (1 jest true).

vector<JakisTyp<(1>2)>> x1;
// Interpretacja:
//   Nawiasy wymuszają ocenę wyrażenia (1 > 2), które jest false,
//   więc otrzymujemy JakisTyp<false>.
//   Następnie parser widzi poprawny deklarator "x1".
//   Całość jest poprawną deklaracją w C++11.
//   (1 > 2) jest false.
```

***

#### Jawne operatory konwersji (explicit conversion operators)

W C++98 słowo kluczowe `explicit` można było stosować tylko do konstruktorów, aby zapobiec **niejawnym konwersjom typu** wykonywanym przez konstruktory jednoargumentowe. Nie działało to jednak dla **operatorów konwersji**.

Przykład problemu:

* inteligentny wskaźnik może mieć `operator bool()`,
* dzięki temu można go używać w instrukcjach warunkowych:

```cpp
if (inteligentnyWskaznik) { ... }
```

* ale `bool` w C++ jest **typem arytmetycznym**,
* więc może konwertować się niejawnie do `int`, `double`, itd.,
* co pozwala na niezamierzone operacje matematyczne.

To klasyczny problem znany jako **idiom bezpiecznego boola** (_safe bool idiom_).

##### `explicit` dla operatorów konwersji

C++11 pozwala oznaczać operatory konwersji jako `explicit`, np.:

```cpp
explicit operator bool() const;
```

Efekt:

* operator **nie może być użyty w konwersjach niejawnych**,

* ale **może być użyty w kontekstach wymagających wartości logicznej**, takich jak:

  * warunek `if`,
  * warunek pętli `while` / `for`,
  * operatory logiczne (`&&`, `||`, `!`).

Czyli:

* `if (obj)` → **dozwolone**,
* `int x = obj;` → **błąd**,
* `double y = obj;` → **błąd**.

To elegancko rozwiązuje problem **safe bool**.

###### Uzupełnienie (C++20): `explicit(bool)` — warunkowy explicit

C++20 pozwala uzależnić `explicit` od wyrażenia `bool` obliczanego w czasie kompilacji. Przydatne przy pisaniu typów opakowujących, które chcą zachować właściwości konwersji opakowanego typu:

```cpp
#include <string>
#include <type_traits>
#include <utility>

template <typename T>
struct Opakowanie
{
    T wartosc;

    // Konstruktor jest jawny (explicit) tylko wtedy, gdy U NIE jest niejawnie konwertowalny do T.
    template <typename U>
    explicit(!std::is_convertible_v<U, T>)
    Opakowanie(U&& v) : wartosc(std::forward<U>(v)) {}
};

Opakowanie<double> a = 42;           // OK — int niejawnie konwertuje się do double, więc konstruktor nie jest explicit
// Opakowanie<std::string> b = 42;   // błąd — int nie konwertuje się niejawnie do std::string, konstruktor jest explicit
Opakowanie<std::string> c("ala");    // OK — inicjalizacja bezpośrednia działa zawsze
```

Przed C++20 uzyskanie takiego zachowania wymagało dwóch osobnych konstruktorów z `std::enable_if`.

***

#### `noexcept` — specyfikacja i operator braku wyjątków

W C++03 istniał mechanizm **dynamicznych specyfikacji wyjątków** (`throw(...)`), pozwalający deklarować, jakie wyjątki funkcja może rzucić:

```cpp
void funkcja() throw(std::runtime_error); // może rzucić tylko runtime_error
void inna()    throw();                   // nie rzuca żadnych wyjątków
```

W praktyce mechanizm ten okazał się nieudany:

* sprawdzanie odbywało się **w czasie wykonywania**, nie kompilacji,
* naruszenie specyfikacji powodowało wywołanie `std::unexpected()`, a nie błąd kompilacji,
* kompilatory nie mogły na tej podstawie robić optymalizacji,
* kod obsługi był kosztowny nawet gdy wyjątki nie były rzucane.

C++11 zastępuje go słowem kluczowym `noexcept`.

##### `noexcept` jako specyfikator

Oznacza, że funkcja **nie rzuca wyjątków**:

```cpp
void funkcja() noexcept;          // nie rzuca wyjątków
void inna()    noexcept(true);    // równoważne — nie rzuca
void jeszcze() noexcept(false);   // może rzucać (domyślne zachowanie)
```

Jeśli funkcja oznaczona `noexcept` rzuci wyjątek, program wywołuje `std::terminate()` (to, czy stos zostanie wcześniej rozwinięty, zależy od implementacji). Wyjątek nigdy nie opuści takiej funkcji, więc kompilator nie musi generować kodu odpowiedzialnego za rozwijanie stosu.

Kompilator może wykorzystać `noexcept` do **optymalizacji** — np. `std::vector` użyje konstruktora przenoszącego zamiast kopiującego tylko wtedy, gdy przenoszenie jest `noexcept`. Bez tej gwarancji musi kopiować, żeby zachować silną gwarancję wyjątków przy realokacji.

Dlatego konstruktory przenoszące i operatory przenoszące powinny być oznaczone `noexcept` wszędzie tam, gdzie to możliwe:

```cpp
class Bufor
{
    int* dane;
    std::size_t rozmiar;

public:
    Bufor(const Bufor& inny);     // klasa jest też kopiowalna (ciało pominięto dla czytelności)

    Bufor(Bufor&& inny) noexcept  // bez noexcept vector przy realokacji wybrałby kopiowanie zamiast przenoszenia
        : dane(inny.dane), rozmiar(inny.rozmiar)
    {
        inny.dane = nullptr;
        inny.rozmiar = 0;
    }
};
```

***

##### `noexcept` jako operator

`noexcept(wyrażenie)` użyte jako **operator** (nie specyfikator) zwraca `bool` w czasie kompilacji — `true` jeśli wyrażenie nie może rzucić wyjątku:

```cpp
int x = 5;
constexpr bool a = noexcept(x + 1);      // true — dodawanie int nie rzuca
constexpr bool b = noexcept(new int(1)); // false — new może rzucić bad_alloc
```

Pozwala to warunkowo oznaczać funkcje jako `noexcept` na podstawie właściwości używanych przez nie typów:

```cpp
template <typename T>
void zamien(T& a, T& b) noexcept(std::is_nothrow_move_constructible_v<T> && std::is_nothrow_move_assignable_v<T>)
{
    T tmp = std::move(a);
    a = std::move(b);
    b = std::move(tmp);
}
```

Funkcja `zamien` jest `noexcept` dokładnie wtedy, gdy zarówno konstruowanie przenoszące, jak i przypisanie przenoszące `T` są `noexcept` (funkcja używa obu tych operacji). Wymaga to nagłówków `<utility>` i `<type_traits>`.

***

##### Uzupełnienie (C++17): `noexcept` jako część typu funkcji

Od C++17 `noexcept` jest częścią **typu** funkcji, a nie tylko jej deklaracji. Wskaźnik do funkcji `noexcept` i wskaźnik do zwykłej funkcji to różne typy:

```cpp
void f() noexcept;
void g();

void (*pf)() noexcept = &f; // OK
void (*pg)() noexcept = &g; // błąd — g() nie jest noexcept
```

Przed C++17 obie deklaracje miały ten sam typ wskaźnika, co uniemożliwiało kompilatorowi i narzędziom statycznej analizy dokładniejsze sprawdzanie gwarancji wyjątków.

***

#### Aliasowanie szablonów (template aliases)

W C++03 można było tworzyć `typedef`, ale tylko jako alias **konkretnego typu**, np.:

* alias typu zwykłego,
* alias konkretnej specjalizacji szablonu.

Nie można było tworzyć aliasów **samych szablonów**.

Przykład niepoprawny w C++03:

```cpp
template <typename Pierwszy, typename Drugi, int Trzeci>
class JakisTyp;

template <typename Drugi>
typedef JakisTyp<InnyTyp, Drugi, 5> NazwaTypedefu; // Niepoprawne w C++03
```

##### Aliasy szablonów przez `using`

C++11 wprowadza składnię:

```cpp
template <typename Pierwszy, typename Drugi, int Trzeci>
class JakisTyp;

template <typename Drugi>
using NazwaTypu = JakisTyp<InnyTyp, Drugi, 5>;
```

To jest **pełnoprawny alias szablonu**.

***

##### `using` jako nowoczesny zamiennik `typedef`

```cpp
typedef void (*TypFunkcji)(double); // stary styl
using TypFunkcji = void (*)(double); // nowy styl
```

Zalety `using`:

* czytelniejszy,
* działa z aliasami szablonów,
* lepiej współpracuje z `template <...>`.

***

##### (C++14): zmienne szablonowe (variable templates)

W poprzednich wersjach C++ szablonami mogły być jedynie funkcje, klasy oraz aliasy typów. C++14 rozszerza ten mechanizm, pozwalając tworzyć **szablonowe zmienne** — czyli zmienne, których typ i wartość zależą od parametru szablonu.

Przykładowo, można zdefiniować stałą `PI` zależną od typu:

```cpp
template <typename T>
constexpr T PI = T(3.141592653589793238462643383);
```

Dzięki temu:

```cpp
double d = PI<double>;       // 3.1415926535897931...
float  f = PI<float>;        // 3.1415927f
int    i = PI<int>;          // 3
```

Zmienne szablonowe podlegają **tym samym zasadom specjalizacji**, co funkcje i klasy szablonowe:

```cpp
template <>
constexpr const char* PI<const char*> = "pi";
```

Mechanizm ten jest szczególnie przydatny do definiowania:

* stałych zależnych od typu (np. `epsilon<T>`, `zero<T>`, `identity<T>`),
* parametrów konfiguracyjnych w metaprogramowaniu,
* wartości używanych w kontekstach `constexpr`.

Zmienne szablonowe stanowią naturalne uzupełnienie aliasów szablonów z C++11 i są ważnym elementem nowoczesnego stylu programowania szablonowego.

***

#### Unia bez ograniczeń (unrestricted unions)

W C++03 unie (`union`) miały poważne ograniczenia:

* nie mogły zawierać obiektów z **nietrywialnym konstruktorem** lub **destruktorem**,
* nie mogły zawierać typów z nietrywialnymi funkcjami specjalnymi.

C++11 **znosi część tych ograniczeń**.

Jeśli unia zawiera typ z nietrywialnymi funkcjami specjalnymi, to:

* kompilator **nie wygeneruje automatycznie** odpowiednich funkcji specjalnych dla unii,
* trzeba je zdefiniować ręcznie.

Przykład unii dozwolonej w C++11:

```cpp
#include <new> // Potrzebne do użycia placement 'new'.

struct Punkt
{
    int a;
    int b;

    Punkt() {}

    Punkt(int x, int y)
        : a(x), b(y) {}
};

union MojaUnia
{
    int z;
    double w;
    Punkt p; // Niepoprawne w C++03; poprawne w C++11.

    // Z powodu składowej Punkt, teraz potrzebna jest definicja konstruktora.
    MojaUnia() {}

    MojaUnia(const Punkt& punktParam)
        : p(punktParam) {} // Konstruuje obiekt Punkt z użyciem listy inicjalizacyjnej.

    MojaUnia& operator=(const Punkt& punktParam)
    {
        // Przypisuje obiekt Punkt z użyciem placement 'new'.
        new (&p) Punkt(punktParam);
        return *this;
    }
};
```

Zmiany te **nie psują istniejącego kodu**, ponieważ jedynie **luzują wcześniejsze ograniczenia**.

***

#### (C++17): Zagnieżdżone przestrzenie nazw

W C++03 i C++11 zagnieżdżone przestrzenie nazw wymagały osobnych definicji dla każdego poziomu:

```cpp
namespace Firma
{
    namespace Modul
    {
        namespace Szczegoly
        {
            void funkcja();
        }
    }
}
```

C++17 wprowadza skróconą składnię z operatorem `::`:

```cpp
namespace Firma::Modul::Szczegoly
{
    void funkcja();
}
```

Obie formy są równoważne. Skrócona składnia poprawia czytelność w dużych projektach, gdzie głęboko zagnieżdżone przestrzenie nazw są powszechne.

> **Uwaga:** skrócona składnia służy wyłącznie do **definiowania** przestrzeni nazw. Dostęp do elementów nadal używa `::`, np. `Firma::Modul::Szczegoly::funkcja()`.

##### Uzupełnienie (C++20): `inline` w zagnieżdżonych przestrzeniach nazw

C++20 rozszerza składnię z C++17, pozwalając używać `inline` również w skróconej formie zagnieżdżonych przestrzeni nazw:

```cpp
namespace Firma::inline V2::Szczegoly
{
    void funkcja();
}
```

To zachowuje wszystkie właściwości `inline namespace` (przestrzeni nazw, której nazwy są widoczne tak, jakby należały do przestrzeni nadrzędnej — używa się jej m.in. do wersjonowania bibliotek) (m.in. automatyczne „eksportowanie” nazw z przestrzeni `V2`), a jednocześnie pozwala korzystać z czytelnej składni wprowadzonej w C++17.

***

#### (C++17): `if constexpr` — kompilacyjne rozgałęzianie kodu

W szablonach często chcemy wykonać różny kod w zależności od właściwości typu. Przed C++17 wymagało to specjalizacji szablonów lub techniki SFINAE (Substitution Failure Is Not An Error — mechanizm, w którym nieudane podstawienie typu powoduje odrzucenie przeciążenia, a nie błąd kompilacji) — obu skomplikowanych.

Przykład problemu w C++11/14 — funkcja wypisująca wartość, inaczej dla liczb i napisów:

```cpp
//  C++11: trzeba pisać dwie specjalizacje
template <typename T>
void wypisz(T val) { std::cout << val; }

template <>
void wypisz(std::string val) { std::cout << '"' << val << '"'; }
```

C++17 wprowadza `if constexpr` — instrukcję warunkową ewaluowaną **w czasie kompilacji**. Gałąź, której warunek jest fałszywy, **nie jest instancjonowana** (nie jest w pełni kompilowana) dla danej instancji szablonu:

```cpp
#include <type_traits>

template <typename T>
void wypisz(T val)
{
    if constexpr (std::is_same_v<T, std::string>)
    {
        std::cout << '"' << val << '"'; // kompilowane tylko dla T = std::string
    }
    else
    {
        std::cout << val;               // kompilowane dla pozostałych typów
    }
}
```

Kluczowa różnica względem zwykłego `if`: odrzucona gałąź **nie musi być poprawna** dla danego typu — kompilator nie sprawdza konstrukcji zależnych od parametru szablonu (składnia musi jednak być poprawna). Dzięki temu można w jednej funkcji używać operacji dostępnych tylko dla niektórych typów:

```cpp
template <typename T>
auto pobierzWartosc(T t)
{
    if constexpr (std::is_pointer_v<T>)
        return *t;  // dereferencja — poprawna tylko dla wskaźników
    else
        return t;
}
```

Bez `if constexpr` kompilator próbowałby skompilować `*t` nawet dla typów niebędących wskaźnikami i zgłaszał błąd.

> **Uwaga:** odrzucanie gałęzi działa tylko dla konstrukcji **zależnych od parametru szablonu**. Poza szablonem (lub gdy warunek nie zależy od parametrów) obie gałęzie są w pełni sprawdzane, więc `if constexpr` zachowuje się tam jak zwykły `if` z warunkiem stałym.

***

#### (C++17): Structured bindings — destrukturyzacja obiektów

C++17 wprowadza składnię pozwalającą rozłożyć strukturę, krotkę lub tablicę na nazwane zmienne w jednej deklaracji:

```cpp
auto [a, b] = pobierzDwieWartosci();
```

**Dla struktur i klas:**

```cpp
struct Punkt { int x; int y; };

Punkt p = {3, 7};
auto [x, y] = p;  // x == 3, y == 7
```

**Dla krotek i par:**

```cpp
std::pair<int, std::string> para = {42, "ala"};
auto [liczba, tekst] = para;  // liczba == 42, tekst == "ala"
```

**Dla tablic:**

```cpp
int tab[3] = {1, 2, 3};
auto [a, b, c] = tab;  // a == 1, b == 2, c == 3
```

**Najczęstsze zastosowanie — iteracja po mapie:**

```cpp
std::map<std::string, int> mapa = {{"ala", 1}, {"ola", 2}};

for (const auto& [klucz, wartosc] : mapa)
{
    std::cout << klucz << ": " << wartosc << "\n";
}
```

Przed C++17 trzeba było pisać:

```cpp
for (const auto& para : mapa)
{
    std::cout << para.first << ": " << para.second << "\n";
}
```

**Wiązanie przez referencję:**

```cpp
auto& [x, y] = p;  // x i y są referencjami do pól p
x = 10;            // modyfikuje p.x
```

Structured bindings działają dla:

* klas i struktur, w których wszystkie niestatyczne pola są publiczne i pochodzą z jednej klasy (bez pól prywatnych),
* typów z `std::tuple_size` i `std::get` (krotki, pary),
* tablic C-stylowych o znanym rozmiarze.

##### Uzupełnienie (C++26): paczki, atrybuty i warunki w wiązaniach strukturalnych

C++26 dodaje trzy drobne, ale przydatne rozszerzenia.

**Paczka w wiązaniu.** Jedno z wiązań może być paczką (`...nazwa`) i przejąć wszystkie pozostałe elementy. Pozwala to napisać funkcję generyczną, która rozkłada dowolną strukturę lub krotkę:

```cpp
template <typename T>
void wypisz_wszystko(const T& obiekt)
{
    const auto& [...pola] = obiekt;           // pola to paczka: tyle nazw, ile elementów ma obiekt

    ((std::cout << pola << " "), ...);        // wyrażenie składane (fold) po wszystkich polach
    std::cout << "\n";
}

struct Punkt { int x; int y; };

// wypisz_wszystko(Punkt{3, 7}) wypisze: 3 7
// wypisz_wszystko(std::tuple{1, 2.5, 'a'}) wypisze: 1 2.5 a
```

Paczka może też stać na końcu, po nazwanych wiązaniach: `auto [pierwszy, ...reszta] = krotka;`.

**Atrybuty przy pojedynczych wiązaniach.** Atrybut można dopisać do konkretnej nazwy, np. żeby wyciszyć ostrzeżenie o nieużywanej zmiennej:

```cpp
auto [x [[maybe_unused]], y] = pobierzPunkt();   // używamy tylko y; x nie wywoła ostrzeżenia
```

**Wiązanie jako warunek.** Deklarację wiązania strukturalnego można umieścić w warunku `if`, `while`, `for` czy `switch` — wynik jest konwertowany na `bool` w całości.

```cpp
#include <charconv>

const char tekst[] = "123";
int liczba = 0;

// from_chars zwraca strukturę {wskaznik, kod_bledu}; w C++26 jej konwersja do bool oznacza "sukces"
if (auto [koniec, kod] = std::from_chars(tekst, tekst + 3, liczba))
{
    std::cout << "Wczytano: " << liczba << "\n";    // wypisze 123
}
```

Dodano do tego `explicit operator bool` dla `std::from_chars_result` i `std::to_chars_result`, dlatego powyższy zapis działa.

##### Uzupełnienie (C++26): nazwa zastępcza `_`

Często trzeba utworzyć zmienną, której nazwy nikt nie użyje — np. obiekt blokujący (`std::lock_guard`) albo element wiązania strukturalnego, który nas nie interesuje. Do C++23 trzeba było wymyślać unikatową nazwę, żeby uniknąć błędu „ponowna deklaracja”. C++26 pozwala użyć nazwy `_`, która może występować **wielokrotnie w tym samym zakresie**:

```cpp
std::mutex m1, m2;

void praca()
{
    std::lock_guard _(m1);     // blokada pierwszego muteksu (nazwa nieistotna)
    std::lock_guard _(m2);     // druga blokada — bez błędu "ponowna deklaracja _"

    auto [x, _] = daj();       // interesuje nas tylko pierwszy element pary
    auto [y, _] = daj();       // kolejne wiązanie z _ w tym samym zakresie — również poprawne
}                              // blokady zwalniane są (w odwrotnej kolejności) przy wyjściu z funkcji
```

Nazwa `_` jest dozwolona dla zmiennych lokalnych, wiązań strukturalnych, przechwytywania z inicjalizatorem w lambdach (`[_ = ustaw()]`) oraz niestatycznych pól klas. Jeśli w zakresie są dwie takie deklaracje, **odwołanie** się do `_` jest błędem (kompilator nie wie, do której), więc nazwa służy tylko tam, gdzie wartość nie jest potrzebna. Kompilator nie ostrzega o nieużywaniu zmiennych o nazwie `_`.

***

#### (C++17): Inicjalizatory w `if` i `switch`

C++17 pozwala umieścić instrukcję inicjalizującą bezpośrednio w warunku `if` i `switch`, analogicznie do inicjalizatora w pętli `for`:

```cpp
if (inicjalizator; warunek)
{
    // ...
}
```

**Przykład z mapą — szukanie elementu:**

```cpp
// Przed C++17:
auto it = mapa.find("klucz");
if (it != mapa.end())
{
    uzyj(it->second);
}
// it jest widoczne poza blokiem if — zanieczyszcza zakres

// C++17:
if (auto it = mapa.find("klucz"); it != mapa.end())
{
    uzyj(it->second);
}
// it istnieje tylko wewnątrz bloku if
```

Zmienna zadeklarowana w inicjalizatorze jest widoczna **w obu gałęziach** `if` (zarówno `if`, jak i `else`), ale nie poza blokiem:

```cpp
if (auto wynik = oblicz(); wynik > 0)
{
    std::cout << "dodatni: " << wynik;
}
else
{
    std::cout << "niedodatni: " << wynik; // wynik dostępny też tutaj
}
// wynik niedostępny tutaj
```

**Dla `switch`:**

```cpp
switch (auto status = pobierzStatus(); status)
{
    case 0: /* ... */ break;
    case 1: /* ... */ break;
}
```

Główna zaleta: ograniczenie zasięgu zmiennych pomocniczych do bloku, w którym są potrzebne, bez konieczności tworzenia sztucznych zakresów przez `{}`.

##### Uzupełnienie (C++23): deklaracja aliasu w instrukcji inicjalizującej

Od C++23 w instrukcji inicjalizującej (pierwsza część `for`, `if`, `switch` i pętli po zakresie) można umieścić **deklarację aliasu** (`using`):

```cpp
std::vector<std::pair<int, std::string>> lista = { {1, "jeden"}, {2, "dwa"} };

// Alias Wpis istnieje tylko w obrębie tej pętli.
for (using Wpis = std::pair<int, std::string>; const Wpis& w : lista)
{
    std::cout << w.first << " " << w.second << "\n";
}
```

Wcześniej w tym miejscu można było użyć `typedef` (jest zwykłą deklaracją), ale nie aliasu `using` — C++23 usuwa tę niespójność.

***

#### (C++17): `typename` w parametrach szablonu szablonu

Przed C++17 parametr szablonu szablonu (_template template parameter_) wymagał użycia słowa kluczowego `class`, nawet jeśli w innych kontekstach dopuszczalne było `typename`:

```cpp
// C++11/14: tylko class — typename niedozwolone
template <template <class> class Kontener>
void funkcja();

// C++17: typename również dozwolone
template <template <typename> typename Kontener>
void funkcja();
```

Obie formy są równoważne — zmiana ma charakter czysto kosmetyczny, ujednolicając składnię z resztą języka, gdzie `typename` i `class` w parametrach szablonu są wymienne.

***

#### (C++17): Dedukcja argumentów szablonu klasy (CTAD)

Przed C++17 kompilator potrafił dedukować typy dla **funkcji** szablonowych, ale nie dla **klas** szablonowych. Przy tworzeniu obiektów trzeba było podawać typy jawnie lub używać funkcji pomocniczych (`make_pair`, `make_tuple` itd.):

```cpp
// C++11/14 — typy trzeba podać jawnie
std::pair<int, double> p(42, 3.14);

// ...lub użyć funkcji pomocniczej
auto p = std::make_pair(42, 3.14);
```

C++17 wprowadza **dedukcję argumentów szablonu klasy** (CTAD — _Class Template Argument Deduction_): kompilator może wywnioskować parametry szablonu klasy z argumentów konstruktora:

```cpp
std::pair p(42, 3.14);        // deduuje std::pair<int, double>
std::vector v{1, 2, 3};       // deduuje std::vector<int>
std::tuple t(1, 2.5, "ala");  // deduuje std::tuple<int, double, const char*>
```

**Przewodniki dedukcji (deduction guides)**

Czasem kompilator nie może wywnioskować typów automatycznie — wtedy autor klasy może dostarczyć jawny **przewodnik dedukcji**:

```cpp
template <typename T>
struct Opakowanie
{
    T wartosc;
    Opakowanie(T v) : wartosc(v) {}
};

// Przewodnik dedukcji — nie jest konieczny tutaj, ale pokazuje składnię:
template <typename T>
Opakowanie(T) -> Opakowanie<T>;

Opakowanie o(42);  // deduuje Opakowanie<int>
```

Standardowa biblioteka C++17 dostarcza przewodniki dedukcji dla swoich szablonów tam, gdzie dedukcja z konstruktorów nie wystarcza (np. kontenery tworzone z pary iteratorów), dzięki czemu funkcje pomocnicze jak `std::make_pair` często stają się zbędne (choć `make_pair` robi też m.in. `decay` argumentów, więc nie zawsze jest równoważne).

##### Uzupełnienie (C++20): CTAD dla agregatów i aliasów szablonów

C++20 rozszerza CTAD, umożliwiając dedukcję typów również dla agregatów i aliasów szablonów:

* **agregatów** — kompilator tworzy przewodnik dedukcji na podstawie pól agregatu:

```cpp
template <typename T>
struct Para { T pierwszy; T drugi; };

Para p{1, 2};   // C++20: dedukuje Para<int>; w C++17 trzeba było napisać własny przewodnik dedukcji
```

* **aliasów szablonów**, np.:

```cpp
template <typename T>
using Vec = std::vector<T>;

Vec v{1, 2, 3};   // C++20: dedukuje Vec<int> → std::vector<int>
```

Dzięki temu CTAD obejmuje więcej konstrukcji języka i eliminuje kolejne przypadki, w których wcześniej trzeba było podawać typy jawnie.

##### Uzupełnienie (C++23): CTAD z dziedziczonych konstruktorów

C++23 pozwala, aby konstruktory **odziedziczone** przez `using` brały udział w dedukcji argumentów szablonu klasy:

```cpp
template <typename T>
struct Pudelko
{
    Pudelko(T wartosc) { /* ... */ }
};

template <typename T>
struct Pochodna : Pudelko<T>
{
    using Pudelko<T>::Pudelko;   // dziedziczymy konstruktor
};

Pochodna p(42);   // C++23: dedukcja daje Pochodna<int>
                  // C++20: błąd — odziedziczone konstruktory nie uczestniczyły w CTAD
```

***

#### (C++17): `auto` jako typ parametru szablonu niebędącego typem

Szablony mogą przyjmować nie tylko typy, ale też **wartości** jako parametry (tzw. _non-type template parameters_). Przed C++17 typ takiej wartości trzeba było podać jawnie:

```cpp
// C++11/14 — typ parametru musi być jawny
template <int N>
struct Tablica { int dane[N]; };

template <std::size_t N>
struct InnaStruktura { /* ... */ };
```

C++17 pozwala użyć `auto`, żeby kompilator sam wywnioskował typ parametru:

```cpp
template <auto N>
struct Tablica { int dane[N]; };

Tablica<42>  t1; // N ma typ int
Tablica<42u> t2; // N ma typ unsigned int
```

Przydatne gdy chcemy napisać szablon działający dla różnych typów całkowitych bez powielania kodu:

```cpp
template <auto Wartosc>
constexpr auto podwoj()
{
    return Wartosc * 2;
}

podwoj<21>();    // zwraca int 42
podwoj<21u>();   // zwraca unsigned int 42
podwoj<21ll>();  // zwraca long long 42
```

***

#### (C++17): Zmienne `inline`

W C++ obowiązuje **reguła jednej definicji** (ODR — _One Definition Rule_): zmienna globalna lub statyczna może być **zdefiniowana tylko raz** w całym programie. Funkcje można oznaczać jako `inline`, co pozwala umieszczać ich definicje w nagłówkach — kompilator zapewnia, że mimo wielokrotnego dołączenia nagłówka powstanie tylko jedna definicja. Zmienne nie miały analogicznego mechanizmu.

Przed C++17 umieszczenie definicji zmiennej w nagłówku i dołączenie go w wielu plikach `.cpp` powodowało błąd linkera:

```cpp
// naglowek.h
int licznik = 0; // błąd: wielokrotna definicja przy dołączeniu w wielu plikach
```

Standardowe obejście: deklaracja `extern` w nagłówku i definicja w jednym pliku `.cpp`:

```cpp
// naglowek.h
extern int licznik;

// naglowek.cpp
int licznik = 0;
```

C++17 wprowadza zmienne `inline` — działają analogicznie do funkcji `inline`:

```cpp
// naglowek.h
inline int licznik = 0; // można dołączyć w wielu plikach — linker scala w jedną definicję
```

Jest to szczególnie przydatne dla **stałych i zmiennych statycznych w klasach**, które przed C++17 wymagały osobnej definicji w pliku `.cpp`:

```cpp
// C++11/14
struct Konfiguracja
{
    static const int MAX = 100;      // deklaracja w klasie
};
const int Konfiguracja::MAX;         // osobna definicja w .cpp — wymagana, gdy obiekt jest używany tak, że potrzebny jest jego adres (odr-use)

// C++17
struct Konfiguracja
{
    static inline const int MAX = 100;   // definicja bezpośrednio w klasie
};
```

**Statyczne składowe klasy** oznaczone `constexpr` są od C++17 **niejawnie `inline`**, więc ten konkretny przypadek nie wymaga jawnego `inline`.

***

#### (C++17): Gwarantowane pominięcie kopiowania (copy elision)

Gdy funkcja zwraca obiekt przez wartość, C++ teoretycznie tworzy obiekt tymczasowy i kopiuje go (lub przenosi) do miejsca docelowego. W praktyce kompilatory od dawna stosowały optymalizację **RVO** (_Return Value Optimization_), która eliminowała to kopiowanie — ale była **opcjonalna**. Kompilator mógł, ale nie musiał jej zastosować. Oznaczało to, że typ zwracany musiał mieć dostępny konstruktor kopiujący lub przenoszący, nawet jeśli w praktyce nigdy nie był wywoływany.

C++17 **gwarantuje** pominięcie kopiowania w konkretnym przypadku: gdy prvalue (obiekt tymczasowy bez nazwy) jest używane do inicjalizacji obiektu tego samego typu. Obiekt tymczasowy jest konstruowany **bezpośrednio** w miejscu docelowym — nie ma żadnego pośredniego kopiowania ani przenoszenia:

```cpp
struct NieKopiowalny
{
    NieKopiowalny() = default;
    NieKopiowalny(const NieKopiowalny&) = delete;
    NieKopiowalny(NieKopiowalny&&) = delete;
};

NieKopiowalny stworz()
{
    return NieKopiowalny(); // C++17: OK — obiekt konstruowany bezpośrednio w miejscu docelowym
}

NieKopiowalny obj = stworz(); // C++17: OK — żadne kopiowanie ani przenoszenie nie ma miejsca
```

W C++11/14 powyższy kod był błędem kompilacji — mimo że kompilator i tak nie kopiowałby obiektu, standard wymagał **dostępności** konstruktora kopiującego lub przenoszącego.

**Co jest gwarantowane, a co nie:**

* **Gwarantowane** (C++17): inicjalizacja z prvalue tego samego typu — `T obj = T(args)` lub zwracanie prvalue z funkcji.
* **Niegwarantowane** (nadal opcjonalne): NRVO (_Named_ RVO) — gdy funkcja zwraca **nazwaną** zmienną lokalną. Kompilatory niemal zawsze to robią, ale standard nadal tego nie wymaga.

```cpp
NieKopiowalny stworz2()
{
    NieKopiowalny lokalny; // nazwana zmienna
    return lokalny;        // błąd kompilacji (także w C++17): NRVO jest opcjonalne, więc
                           // konstruktor kopiujący lub przenoszący musi być dostępny — a tu jest usunięty
}
```

***

#### (C++20): Koncepty (`concept`, `requires`)

Szablony w C++ od początku miały poważną wadę: błędy wynikające z użycia nieodpowiedniego typu ujawniają się dopiero przy instancjacji szablonu i generują często kilkadziesiąt linii nieczytelnych komunikatów kompilatora.

Przykład w C++17 — funkcja sumująca elementy:

```cpp
template <typename T>
T suma(T a, T b)
{
    return a + b;
}

suma("ala", "ola"); // błąd kompilacji — ale komunikat jest trudny do zrozumienia
```

Kompilator zgłosi błąd gdzieś wewnątrz szablonu, nie w miejscu wywołania. Nie ma też żadnej informacji o tym, jakiego typu oczekuje funkcja.

C++20 wprowadza **koncepty** — nazwane zestawy wymagań na typy i wartości, sprawdzane w czasie kompilacji. Pozwalają one:

* jasno określić jakie typy są akceptowane przez szablon,
* generować czytelne komunikaty błędów w miejscu wywołania,
* przeciążać szablony na podstawie właściwości typów.

##### Definiowanie konceptu

```cpp
#include <concepts>

// Koncept: typ T musi obsługiwać operator+, a wynik dodawania musi dać się przekonwertować na T
template <typename T>
concept Dodawalny = requires(T a, T b)
{
    { a + b } -> std::convertible_to<T>;
};
```

Składnia `requires(T a, T b) { wyrażenie; }` to **wyrażenie requires** — sprawdza czy dane wyrażenie jest poprawne dla podanych typów. `{ a + b } -> std::convertible_to<T>` oznacza dodatkowo, że wynik musi być konwertowalny do `T`.

***

##### Używanie konceptu

Trzy sposoby zastosowania konceptu (trzeci nie jest w pełni równoważny — patrz uwaga niżej):

```cpp
// Sposób 1: requires po liście parametrów szablonu
template <typename T>
    requires Dodawalny<T>
T suma(T a, T b) { return a + b; }

// Sposób 2: koncept zamiast typename
template <Dodawalny T>
T suma(T a, T b) { return a + b; }

// Sposób 3: skrócona składnia (abbreviated function template)
auto suma(Dodawalny auto a, Dodawalny auto b) { return a + b; }
```

> **Uwaga:** w sposobie 3 każde `auto` to **osobny parametr szablonu**, więc `a` i `b` mogą mieć różne typy (np. `int` i `double`), o ile oba spełniają koncept. W sposobach 1 i 2 oba argumenty mają ten sam typ `T`.

Teraz wywołanie z nieprawidłowym typem daje czytelny błąd:

```cpp
suma("ala", "ola"); // błąd: typ 'const char*' nie spełnia konceptu Dodawalny
```

Komunikat wskazuje miejsce wywołania i podaje nazwę niespełnionego konceptu.

***

##### Standardowe koncepty (`<concepts>`)

C++20 dostarcza bogaty zestaw gotowych konceptów w nagłówku `<concepts>`:

**Koncepty typów:**

```cpp
std::integral<T>          // typ całkowity (int, long, char...)
std::floating_point<T>    // typ zmiennoprzecinkowy
std::signed_integral<T>   // całkowity ze znakiem
std::unsigned_integral<T> // całkowity bez znaku
```

**Koncepty relacji między typami:**

```cpp
std::same_as<T, U>        // T i U to ten sam typ
std::convertible_to<T, U> // T jest konwertowalny do U
std::derived_from<T, B>   // T dziedziczy po B
std::common_with<T, U>    // T i U mają wspólny typ
```

**Koncepty operacji:**

```cpp
std::equality_comparable<T>      // T obsługuje == i !=
std::totally_ordered<T>          // T obsługuje pełne porównanie
std::copyable<T>                 // T można kopiować
std::movable<T>                  // T można przenosić
std::regular<T>                  // T jest domyślnie inicjalizowalny, kopiowalny i porównywalny na równość (==, !=)
std::invocable<F, Args...>       // F można wywołać z argumentami Args
std::predicate<F, Args...>       // F wywołany z Args... daje wynik, którego można użyć jako warunku (bool)
```

***

##### Wyrażenia `requires` — szczegóły

Wyrażenie `requires` może zawierać cztery rodzaje wymagań:

```cpp
template <typename T>
concept Kontener = requires(T c)
{
    // Wymaganie proste: wyrażenie musi być poprawne
    c.begin();
    c.end();

    // Wymaganie typowe: typ musi istnieć
    typename T::value_type;
    typename T::iterator;

    // Wymaganie złożone: wyrażenie musi być poprawne i mieć określony typ
    { c.size() } -> std::convertible_to<std::size_t>;

    // Wymaganie złożone z noexcept: wyrażenie musi być dodatkowo noexcept
    { c.empty() } noexcept -> std::convertible_to<bool>;

    // Wymaganie zagnieżdżone: dodatkowy warunek, który też musi być spełniony
    requires std::is_default_constructible_v<T>;
};
```

***

##### Klauzula `requires` vs wyrażenie `requires`

Warto odróżnić dwa użycia słowa `requires`:

```cpp
// Klauzula requires — ogranicza szablon (przyjmuje bool)
template <typename T>
    requires std::integral<T>    // klauzula: bool
void f(T x);

// Wyrażenie requires — sprawdza poprawność wyrażeń (zwraca bool)
template <typename T>
    requires requires(T x) { x + x; }  // wyrażenie: sprawdza czy x+x działa
void g(T x);
```

Podwójne `requires requires` jest poprawną składnią — pierwsze to klauzula, drugie to wyrażenie.

***

##### Porównanie z SFINAE

Przed C++20 podobne efekty osiągano przez SFINAE z `std::enable_if`:

```cpp
// C++17 — SFINAE: trudne do czytania i pisania
template <typename T,
          std::enable_if_t<std::is_integral_v<T>, int> = 0>
void f(T x);

// C++20 — koncepty: czytelne i jasne
template <std::integral T>
void f(T x);
```

Koncepty są preferowanym sposobem ograniczania szablonów w C++20 i nowszych. SFINAE nadal działa, ale w nowym kodzie jest wypierane przez koncepty (są czytelniejsze i dają lepsze komunikaty błędów).

##### Uzupełnienie (C++26): dalsze zmiany w konceptach

* **Koncepty i szablony zmiennych jako parametry szablonów szablonów.** Do C++23 parametrem szablonu mógł być typ, wartość lub inny szablon **klasy** (ang. _template template parameter_), ale nie koncept ani szablon zmiennej. C++26 to dopuszcza, więc można napisać szablon, który przyjmuje koncept jako argument:

```cpp
// Szablon przyjmujący koncept (warunek na typ) jako parametr
template <template <typename> concept Warunek, typename T>
constexpr bool spelnia = Warunek<T>;

static_assert(spelnia<std::integral, int>);       // int spełnia std::integral
static_assert(!spelnia<std::integral, double>);   // double nie spełnia
```

* **Kolejność ograniczeń z wyrażeniami składanymi.** Kompilator porównuje ograniczenia, żeby wybrać „bardziej wyspecjalizowaną” funkcję. Wcześniej ograniczenia zawierające wyrażenia składane (`(... && Koncept<Typy>)`) nie były w tym porównaniu rozumiane i prowadziły do niejednoznaczności; C++26 poprawia tę regułę, więc przeciążenia, które intuicyjnie powinny być uporządkowane, są wybierane poprawnie.

***

#### (C++20): Moduły (`import`, `module`)

Od początku C++ kod był organizowany przy pomocy **nagłówków** (pliki `.h`/`.hpp`) dołączanych przez `#include`. System ten ma poważne wady:

* każdy plik `.cpp` dołączający nagłówek **kompiluje go od nowa**,
* symbole z nagłówka trafiają do **globalnej przestrzeni nazw** pliku,
* kolejność dołączania nagłówków może mieć znaczenie,
* makra z jednego nagłówka mogą wpływać na inny,
* czas kompilacji dużych projektów jest bardzo długi.

C++20 wprowadza **moduły** — nowy mechanizm organizacji kodu, który rozwiązuje te problemy.

##### Tworzenie modułu

```cpp
// plik: matematyka.cpp (lub matematyka.ixx na MSVC)

export module matematyka;  // deklaracja modułu

export int dodaj(int a, int b)  // eksportowana funkcja
{
    return a + b;
}

int pomocnicza(int x)  // nieeksportowana — widoczna tylko wewnątrz modułu
{
    return x * 2;
}
```

Słowo `export` przed `module` deklaruje moduł. Słowo `export` przed funkcją lub typem udostępnia go użytkownikom modułu.

***

##### Importowanie modułu

```cpp
// plik: main.cpp

import matematyka;  // importuje moduł — nie #include

int main()
{
    int wynik = dodaj(2, 3);    // 5
    // pomocnicza(5);           // błąd — nie jest eksportowana
}
```

***

##### Eksportowanie bloków i przestrzeni nazw

```cpp
export module geometria;

// Eksportowanie bloku — wygodne dla wielu deklaracji
export
{
    struct Punkt { int x, y; };
    double odleglosc(Punkt a, Punkt b);
}

// Eksportowanie całej przestrzeni nazw
export namespace geo
{
    struct Wektor { double x, y, z; };
    double dlugosc(Wektor v);
}
```

***

##### Partycje modułów

Duże moduły można dzielić na **partycje**:

```cpp
// plik: matematyka-podstawy.cpp
export module matematyka:podstawy;  // partycja 'podstawy' modułu 'matematyka'

export int dodaj(int a, int b) { return a + b; }
```

```cpp
// plik: matematyka.cpp
export module matematyka;

export import :podstawy;  // re-eksportuje partycję
```

***

##### Nagłówkowe jednostki (header units)

Dla stopniowej migracji C++20 pozwala importować tradycyjne nagłówki jako moduły (wsparcie zależne od kompilatora):

```cpp
import <vector>;    // importuje nagłówek standardowy jako moduł
import "moj.h";     // importuje lokalny nagłówek jako moduł
```

***

##### Zalety modułów względem nagłówków

* **Szybsza kompilacja** — moduł jest kompilowany raz, wynik jest buforowany,
* **Izolacja makr** — makra zdefiniowane w module nie przeciekają do importujących,
* **Brak problemów z kolejnością** — moduły nie zależą od kolejności importu,
* **Jawna kontrola eksportu** — dokładnie wiadomo co jest publicznym API modułu.

> **Uwaga praktyczna:** wsparcie kompilatorów dla modułów w C++20 jest wciąż niekompletne lub wymaga specjalnej konfiguracji systemu budowania. GCC 11+, Clang 16+ i MSVC 2019+ mają podstawowe wsparcie. Wsparcie narzędzi budowania pojawiało się stopniowo po 2022 roku (np. CMake z generatorem Ninja od wersji 3.28); klasyczne pliki Makefile radzą sobie z modułami słabo. W nowych projektach można już rozważyć moduły, ale migracja istniejących dużych projektów wymaga czasu.

##### (C++23): moduły standardowe `std` i `std.compat`

C++23 udostępnia całą bibliotekę standardową jako gotowe moduły:

* `import std;` — wszystkie nazwy z przestrzeni nazw `std` (także z nagłówków pochodzących z C, np. `std::printf`),
* `import std.compat;` — to samo, a dodatkowo nazwy z biblioteki C w przestrzeni globalnej (np. `::printf`, `::size_t`).

```cpp
import std;   // zamiast dziesiątek dyrektyw #include

int main()
{
    std::cout << "Witaj, świecie!\n";
}
```

Moduł jest zwykle znacznie szybszy do przetworzenia niż pojedyncze nagłówki. Należy pamiętać, że:

* **makra nie są eksportowane** — np. `assert` lub `errno` nadal wymagają `#include <cassert>` / `#include <cerrno>`,
* wsparcie zależy od kompilatora, biblioteki standardowej i systemu budowania — w wielu środowiskach trzeba je najpierw jawnie włączyć w konfiguracji projektu.

***

#### (C++20): Korutyny (`co_await`, `co_return`, `co_yield`)

**Korutyna** to funkcja, która może **zawiesić swoje wykonanie** w połowie i **wznowić je później** — bez blokowania wątku i bez tworzenia nowego wątku.

Zwykła funkcja działa sekwencyjnie: wchodzi, wykonuje się, wychodzi. Korutyna może wyjść tymczasowo (zawiesić się), a potem wrócić do miejsca zawieszenia i kontynuować.

> **Uwaga:** przed C++20 kompilatory oferowały wersję eksperymentalną — Coroutines TS (ang. _Technical Specification_), z nagłówkiem `<experimental/coroutine>` i przestrzenią nazw `std::experimental`. Nie była ona częścią standardu: jej treść (w nieco zmienionej postaci) weszła do C++20, a eksperymentalny nagłówek usunięto z nowszych kompilatorów i bibliotek. Jeśli w starszych materiałach zobaczysz `std::experimental::coroutine_handle`, w nowym kodzie używaj `std::coroutine_handle` z `<coroutine>`.

##### Trzy nowe słowa kluczowe

* `co_return` — kończy korutynę i opcjonalnie zwraca wartość,
* `co_yield` — zawiesza korutynę i przekazuje wartość odbiorcy (np. kolejny element generatora),
* `co_await` — czeka na zakończenie operacji asynchronicznej (jeśli wynik nie jest jeszcze gotowy, zawiesza korutynę).

Każda funkcja zawierająca którekolwiek z tych słów kluczowych jest automatycznie korutyną.

***

##### Przykład 1 — generator (co_yield)

Korutyna jako generator nieskończonej sekwencji liczb:

```cpp
#include <iostream>
#include <ranges>
#include <generator> // C++23 — w C++20 wymaga własnej implementacji

std::generator<int> liczby_naturalne()
{
    int n = 0;
    while (true)
    {
        co_yield n++;  // zawieś i zwróć n, potem kontynuuj
    }
}

int main()
{
    for (int x : liczby_naturalne() | std::views::take(5))
        std::cout << x << " "; // 0 1 2 3 4
}
```

Korutyna `liczby_naturalne` nie oblicza wszystkich liczb z góry — generuje kolejną dopiero gdy jest potrzebna (**lazy evaluation**).

***

##### Przykład 2 — operacja asynchroniczna (co_await)

Typowe zastosowanie: kod asynchroniczny pisany w stylu sekwencyjnym:

```cpp
// Przykład konceptualny — wymaga frameworka asynchronicznego
Task<std::string> pobierzDane(std::string url)
{
    // zawieś korutynę i czekaj na wynik operacji sieciowej
    // wątek jest wolny w tym czasie — może obsługiwać inne zadania
    auto odpowiedz = co_await klient.get(url);
    auto tresc     = co_await odpowiedz.tekst();
    co_return tresc;
}

Task<void> main_task()
{
    std::string dane = co_await pobierzDane("https://przyklad.pl/api");
    std::cout << dane;
}
```

Kod wygląda sekwencyjnie, ale nie blokuje wątku podczas oczekiwania — wątek może w tym czasie wykonywać inne korutyny.

***

##### Jak działają korutyny wewnętrznie

Kompilator tworzy dla korutyny następujące elementy:

* **ramkę korutyny** (_coroutine frame_) — stan lokalnych zmiennych i miejsce zawieszenia,
* obiekt **promise** — kontroluje zachowanie korutyny (co zwraca, jak się zawiesza, jak obsługuje wyjątki),
* **uchwyt** (`std::coroutine_handle`) — niewłaścicielski „wskaźnik” do ramki korutyny; pozwala wznowić lub zniszczyć zawieszoną korutynę (trzymany zwykle w obiekcie zwracanym przez korutynę).

C++20 dostarcza tylko **niskopoziomowe mechanizmy** (`co_await`, `co_yield`, `co_return`, `std::coroutine_handle`, `std::suspend_always`, `std::suspend_never`). Wysokopoziomowe typy jak `Task<T>` czy `Generator<T>` muszą być dostarczone przez bibliotekę lub napisane przez programistę.

> `std::generator<T>` jest dostępny dopiero od C++23 (patrz niżej). W C++20 można używać np. cppcoro lub własnej implementacji.

***

##### (C++23): `std::generator`

Napisanie własnego typu zwracanego przez korutynę (z typem `promise_type`) wymaga kilkudziesięciu linii kodu. Dlatego C++23 dodaje gotowy **generator** — `std::generator<T>` (nagłówek `<generator>`). To korutyna synchroniczna, która **leniwie** produkuje kolejne wartości za pomocą `co_yield`. Sam generator jest **zakresem** (spełnia `std::ranges::input_range` i `std::ranges::view`), więc działa w pętli `for` oraz z widokami i algorytmami z `<ranges>`:

```cpp
#include <generator>
#include <iostream>
#include <ranges>

// Nieskończony ciąg Fibonacciego — każda wartość jest liczona dopiero na żądanie.
std::generator<unsigned long long> fibonacci()
{
    unsigned long long a = 0;
    unsigned long long b = 1;

    while (true)
    {
        co_yield a;                  // zawieś korutynę i przekaż 'a' do pętli
        auto nastepna = a + b;
        a = b;
        b = nastepna;
    }
}

int main()
{
    for (auto liczba : fibonacci() | std::views::take(10))
    {
        std::cout << liczba << ' ';  // 0 1 1 2 3 5 8 13 21 34
    }
}
```

**Delegowanie do innego generatora.** Wyrażenie `co_yield std::ranges::elements_of(zakres)` przekazuje odbiorcy wszystkie elementy zakresu (zwykle innego generatora). Ułatwia to funkcje rekurencyjne, np. przechodzenie drzewa:

```cpp
struct Wezel
{
    int wartosc;
    const Wezel* lewy;
    const Wezel* prawy;
};

// Przechodzenie drzewa binarnego w kolejności rosnącej (in-order).
std::generator<int> przejdz(const Wezel* wezel)
{
    if (wezel == nullptr)
    {
        co_return;                                              // koniec sekwencji
    }

    co_yield std::ranges::elements_of(przejdz(wezel->lewy));    // wszystkie wartości z lewego poddrzewa
    co_yield wezel->wartosc;                                    // wartość bieżącego węzła
    co_yield std::ranges::elements_of(przejdz(wezel->prawy));   // wszystkie wartości z prawego poddrzewa
}
```

Dzięki `elements_of` wartości z zagnieżdżonych generatorów trafiają prosto do odbiorcy, bez przekazywania ich przez każdy poziom rekurencji.

**Reguły i pułapki:**

* **Jednokrotne przejście** — generator jest zakresem jednokierunkowym (ang. _input range_) i można go tylko przenosić, nie kopiować. Elementy odczytuje się raz; wywołanie `begin()` uruchamia korutynę do pierwszego `co_yield`. Nie da się zacząć od nowa — trzeba wywołać funkcję ponownie.
* **Typ elementu** — `std::generator<T>` zwraca elementy jako `T&&`. Aby uniknąć kopiowania dużych obiektów, można zadeklarować referencję, np. `std::generator<const std::string&>`.
* **Parametry przekazuj przez wartość** — korutyna przechowuje swoje parametry w ramce, ale referencja do obiektu tymczasowego przestaje być ważna, zanim generator ruszy. Referencyjne parametry korutyn są częstym źródłem błędów.
* **Wyjątki** — wyjątek rzucony wewnątrz korutyny trafia do kodu, który iteruje po generatorze.
* **Tylko `co_yield`** — generator jest synchroniczny, więc nie można w nim używać `co_await` (nie nadaje się do operacji asynchronicznych).

Dostępny jest także `std::pmr::generator<T>`, który do alokacji ramki korutyny używa alokatora polimorficznego.

***

##### Kiedy używać korutyn

* **Generatory** — leniwa generacja sekwencji danych bez buforowania wszystkiego,
* **Kod asynchroniczny** — operacje I/O, sieciowe, bez blokowania wątków,
* **Potoki przetwarzania danych** — korutyny jako etapy pipeline,
* **Maszyny stanów** — zawieszenie w konkretnym stanie, wznowienie po zdarzeniu.

> **Uwaga praktyczna:** korutyny w C++20 to mechanizm niskopoziomowy. W praktyce używa się ich przez biblioteki wyższego poziomu: **cppcoro**, **Asio** (Boost/standalone), **libcoro**, lub frameworki jak **QCoro** (korutyny w Qt). Bezpośrednie pisanie własnych typów promise jest skomplikowane i zazwyczaj niepotrzebne.

***

#### (C++20): Inicjalizatory oznaczone (designated initializers)

C++20 wprowadza składnię pozwalającą inicjalizować pola struktury **po nazwie**, analogiczną do mechanizmu z języka C99:

```cpp
struct Punkt
{
    int x;
    int y;
    int z = 0;
};

Punkt p = { .x = 1, .y = 2 };       // z == 0 (wartość domyślna)
Punkt q = { .x = 1, .y = 2, .z = 3 };
```

Zalety względem zwykłej inicjalizacji agregatowej:

* kod jest samodokumentujący — widać które pole otrzymuje którą wartość,
* kolejność wartości nie musi być zgadywana z definicji struktury — a gdy ktoś zmieni kolejność pól lub nazwę pola, kompilator zgłosi błąd zamiast po cichu zamienić wartości,
* pola pominięte otrzymują wartość domyślną.

**Ważne ograniczenia:**

* pola muszą być inicjalizowane **w kolejności deklaracji** w strukturze,
* nie można mieszać inicjalizatorów oznaczonych ze zwykłymi,
* działa tylko dla **agregatów** (struktury bez konstruktorów użytkownika, bez dziedziczenia z klas nieagregatowych).

```cpp
Punkt r = { .y = 2, .x = 1 }; // błąd — kolejność odwrotna niż w definicji
Punkt s = { .x = 1, 2 };      // błąd — mieszanie stylów
```

> **Uwaga:** C99 pozwala na inicjalizatory w dowolnej kolejności i z pominięciem pól między oznaczonymi. C++20 jest tu bardziej restrykcyjny.

***

#### (C++20): Operator trójstronnego porównania (`<=>`)

Przed C++20 implementacja pełnego zestawu operatorów porównania dla klasy wymagała pisania sześciu osobnych operatorów: `==`, `!=`, `<`, `>`, `<=`, `>=`. Było to żmudne i podatne na błędy — szczególnie gdy logika porównania była złożona.

C++20 wprowadza **operator trójstronnego porównania** `<=>`, zwany też operatorem statku kosmicznego (_spaceship operator_). Zwraca on nie `bool`, lecz wartość opisującą **relację** między porównywanymi obiektami.

**Typ wyniku zależy od kategorii porównania:**

* `std::strong_ordering` — dla typów z pełnym porządkiem liniowym (np. liczby całkowite): `less`, `equal`, `greater`,
* `std::weak_ordering` — dla typów gdzie równoważność nie oznacza identyczności (np. porównanie case-insensitive napisów): `less`, `equivalent`, `greater`,
* `std::partial_ordering` — dla typów gdzie niektóre pary są nieporównywalne (np. liczby zmiennoprzecinkowe — `NaN` nie jest ani mniejszy, ani większy, ani równy): `less`, `equivalent`, `greater`, `unordered`.

**Użycie:**

```cpp
#include <compare> // definicje std::strong_ordering / weak_ordering / partial_ordering

int a = 3, b = 5;

auto wynik = a <=> b;
// wynik NIE jest liczbą typu int.
// wynik ma typ std::strong_ordering (bo int ma pełny porządek liniowy).
// std::strong_ordering to typ "enum‑like", który może przyjąć jedną z wartości:
//   - std::strong_ordering::less
//   - std::strong_ordering::equal
//   - std::strong_ordering::greater
//
// UWAGA: to NIE są wartości liczbowe (-1, 0, 1)!
// To symboliczne stany opisujące relację między obiektami.

if (wynik < 0)  std::cout << "a < b";
    // Porównanie z 0 działa, bo std::strong_ordering ma przeciążone operatory
    // <, ==, > względem liczby 0.
    // wynik < 0 jest równoważne:
    // wynik == std::strong_ordering::less
    
if (wynik == 0) std::cout << "a == b"; // wynik == std::strong_ordering::equal
if (wynik > 0)  std::cout << "a > b"; // wynik == std::strong_ordering::greater
```

**Automatyczne generowanie operatorów porównania:**

Najważniejsza praktyczna zaleta: zdefiniowanie `operator<=>` w klasie daje operatory `<`, `>`, `<=` i `>=` (kompilator przepisuje je na `<=>`). Operatory `==` i `!=` pochodzą z `operator==`, który kompilator generuje automatycznie tylko wtedy, gdy `operator<=>` zadeklarowano jako `= default`. Dodanie `= default` pozwala kompilatorowi wygenerować porównanie pole po polu:

```cpp
struct Punkt
{
    int x;
    int y;

    auto operator<=>(const Punkt&) const = default;
    // kompilator generuje: ==, !=, <, >, <=, >=
    // porównując kolejno x, potem y
};

Punkt p1{1, 2}, p2{1, 3};

p1 < p2;   // true — x równe, y mniejsze
p1 == p2;  // false
```

**Kiedy `= default` nie wystarczy:**

Jeśli chcemy niestandardowej logiki porównania, definiujemy `operator<=>` ręcznie. Wystarczy zdefiniować `<=>` i `==` — reszta jest generowana automatycznie:

```cpp
struct NapisCI // porównanie case-insensitive
{
    std::string dane;

    std::weak_ordering operator<=>(const NapisCI& inny) const
    {
        // porównanie ignorujące wielkość liter
        return /* ... */;
    }

    bool operator==(const NapisCI& inny) const
    {
        return (*this <=> inny) == std::weak_ordering::equivalent;
    }
};
```

> **Uwaga:** `operator<=>` z `= default` generuje też `operator==` z `= default`. Jeśli definiujesz `<=>` ręcznie, musisz też zdefiniować `==` osobno — kompilator go nie wygeneruje.

##### Uzupełnienie (C++23): łagodniejsze przepisywanie operatora `==`

(Zmiana przyjęta do C++23 jako poprawka, którą kompilatory stosują zwykle także w trybie C++20.)

W C++20 kompilator potrafi automatycznie przepisać wyrażenie `a == b` na wersję odwróconą `b == a` oraz wygenerować `!=` na podstawie `==`. W klasach, które miały własne, ręcznie napisane pary `operator==` i `operator!=` (np. z czasów C++17), mogło to prowadzić do niejednoznaczności lub zaskakującego wyboru przeciążenia.

C++23 doprecyzowuje regułę: jeśli dla danego `operator==` zadeklarowano **pasujący `operator!=`**, kompilator **nie używa** tego `==` do przepisywania. Dzięki temu kod napisany dla C++17, który definiuje oba operatory ręcznie, zachowuje się w C++23 tak samo jak wcześniej, a nowe klasy nadal mogą korzystać z automatycznego generowania.

***

#### (C++23): Jawny parametr obiektu (deducing this)

Do C++20 funkcja składowa miała **ukryty** parametr `this`. Jeśli chcieliśmy, aby ta sama funkcja działała inaczej dla obiektu `const`, nie-`const`, l-wartości i r-wartości, trzeba było pisać nawet cztery prawie identyczne przeciążenia.

C++23 pozwala zadeklarować ten parametr **jawnie**, jako pierwszy parametr oznaczony słowem `this`:

```cpp
#include <utility>   // std::forward_like
#include <vector>

struct Kolekcja
{
    std::vector<int> dane;

    // Jedna definicja zamiast czterech wersji (const / nie-const x l-wartość / r-wartość).
    // Self jest dedukowane jak w zwykłym szablonie funkcji.
    template <typename Self>
    auto&& at(this Self&& self, std::size_t indeks)
    {
        // forward_like przekazuje element z taką samą "const-owością"
        // i kategorią wartości, jak obiekt self.
        return std::forward_like<Self>(self.dane[indeks]);
    }
};

Kolekcja k{ {1, 2, 3} };
const Kolekcja kc{ {4, 5, 6} };

k.at(0) = 10;          // zwraca int&
int x = kc.at(0);      // zwraca const int&
int y = Kolekcja{ {7, 8} }.at(1);   // zwraca int&& (obiekt tymczasowy)
```

##### Rekurencyjne lambdy

Jawny parametr obiektu pozwala lambdzie odwołać się do samej siebie bez `std::function`:

```cpp
auto silnia = [](this auto&& self, int n) -> int
{
    return n <= 1 ? 1 : n * self(n - 1);   // self to ta sama lambda
};

int wynik = silnia(5);   // 120
```

###### Zastępstwo dla CRTP

Wzorzec CRTP (Curiously Recurring Template Pattern) służył do wywoływania metod klasy pochodnej z klasy bazowej bez funkcji wirtualnych. Wymagał szablonu klasy i `static_cast`:

```cpp
// Klasyczne CRTP (C++03–C++20)
template <typename Pochodna>
struct BazaCRTP
{
    void wypisz()
    {
        static_cast<Pochodna*>(this)->wypiszSzczegoly();
    }
};

struct A : BazaCRTP<A>
{
    void wypiszSzczegoly() { std::cout << "A\n"; }
};

// C++23: klasa bazowa nie musi być szablonem
struct Baza
{
    void wypisz(this auto&& self)
    {
        self.wypiszSzczegoly();   // self ma typ klasy pochodnej
    }
};

struct B : Baza
{
    void wypiszSzczegoly() { std::cout << "B\n"; }
};
```

###### Zasady i ograniczenia

* parametr z `this` musi być **pierwszym** parametrem funkcji,
* funkcja z jawnym parametrem obiektu **nie może być** `static`, `virtual` ani mieć kwalifikatorów `const`/`volatile`/`&`/`&&` po liście parametrów (te informacje wynikają z typu parametru `self`),
* wewnątrz takiej funkcji **nie wolno** używać słowa `this` — zamiast niego używa się nazwy parametru,
* parametr może być też zwykłą wartością: `void f(this Kolekcja self)` — wtedy obiekt jest kopiowany,
* wskaźnik do takiej funkcji składowej (`&Klasa::funkcja`) jest zwykłym wskaźnikiem do funkcji z jawnym pierwszym parametrem.

###### `std::forward_like`

`std::forward_like<T>(x)` (nagłówek `<utility>`) zwraca `x` z takim samym `const` i taką samą kategorią wartości (l-wartość/r-wartość), jaką ma typ `T`. Jest to uogólnienie `std::forward` dla sytuacji, gdy przekazujemy **pole obiektu**, a nie sam obiekt — jak w przykładzie z `Kolekcja::at`.

***

#### (C++23): Wielowymiarowy `operator[]`

W C++20 `operator[]` mógł przyjmować tylko **jeden** argument, a zapis `m[1, 2]` oznaczał użycie operatora przecinka (i był przestarzały). Dla macierzy trzeba było pisać `m(1, 2)` albo `m[1][2]` (co wymagało pośredniego obiektu wiersza).

C++23 pozwala, aby `operator[]` przyjmował **dowolną liczbę argumentów**:

```cpp
#include <cstddef>
#include <vector>

class Macierz
{
public:
    Macierz(std::size_t wiersze, std::size_t kolumny)
        : dane_(wiersze * kolumny), kolumny_(kolumny)
    {
    }

    // operator[] z dwoma argumentami
    double& operator[](std::size_t wiersz, std::size_t kolumna)
    {
        return dane_[wiersz * kolumny_ + kolumna];
    }

    const double& operator[](std::size_t wiersz, std::size_t kolumna) const
    {
        return dane_[wiersz * kolumny_ + kolumna];
    }

private:
    std::vector<double> dane_;
    std::size_t kolumny_;
};

Macierz m(3, 4);
m[1, 2] = 5.0;                 // C++23: dwa argumenty
std::cout << m[1, 2] << "\n";  // 5
```

Jeśli w nawiasach kwadratowych potrzebny jest dawny operator przecinka, trzeba użyć dodatkowych nawiasów: `a[(b, c)]`. Wielowymiarowy `operator[]` jest podstawą dla `std::mdspan` (C++23).

##### Uzupełnienie (C++23): `static operator()` i `static operator[]`

Operator wywołania i operator indeksowania mogą być **statyczne**:

```cpp
struct Kwadrat
{
    // Brak ukrytego parametru this — operator nie potrzebuje obiektu.
    static int operator()(int x)
    {
        return x * x;
    }
};

int wynik = Kwadrat{}(5);   // 25
```

Taki obiekt funkcyjny bez stanu jest tańszy w wywołaniu (nie przekazuje wskaźnika `this`) i łatwiej go zoptymalizować. Podobnie jak w przypadku lambd `static` (patrz wyżej), jest to użyteczne przy obiektach funkcyjnych przekazywanych do algorytmów.

#### (C++26): Refleksja (reflection)

**Refleksja** to możliwość zadawania programowi pytań o niego samego: jakie wartości ma to wyliczenie, jakie pola ma ta struktura, jak nazywa się ta funkcja. W C++ dzieje się to **w czasie kompilacji**, a odpowiedzi można od razu zamienić z powrotem w kod. To najważniejsza nowość C++26.

##### Po co refleksja?

W C++03 (a także C++11–C++23) kompilator „wie” o programie dużo więcej, niż może powiedzieć samemu programowi. Nie da się na przykład ustalić nazwy wartości wyliczenia — każdy zna sytuację, w której trzeba ręcznie napisać:

```cpp
const char* nazwa(Kolor k)
{
    switch (k)
    {
        case Kolor::Czerwony: return "Czerwony";
        case Kolor::Zielony:  return "Zielony";
        case Kolor::Niebieski: return "Niebieski";
    }
    return "?";
}
```

i pamiętać o każdej poprawce po dodaniu nowego koloru. To samo dotyczy serializacji struktur do JSON-a, wypisywania pól do logów, wiązania klas z innymi językami czy bazą danych. Dotąd służyły do tego makra, zewnętrzne generatory kodu (np. `moc` w Qt, `protoc`) albo sztuczki z szablonami ograniczone do pól publicznych i prostych struktur. Refleksja pozwala napisać to **raz, w samym C++**, i działa dla dowolnego typu.

> **Dostępność:** GCC 16 (kwiecień 2026) obsługuje refleksję po dodaniu opcji `-std=c++26 -freflection`.

##### Dwa nowe operatory: `^^` i `[: :]`

* **`^^x`** (operator odbicia, ang. _reflection operator_) — zamienia „coś z programu” (typ, zmienną, funkcję, składową, przestrzeń nazw, wartość wyliczenia…) na **wartość typu `std::meta::info`**. Taka wartość jest „uchwytem” opisującym ten byt; można ją przekazywać do funkcji, trzymać w zmiennych i porównywać.
* **`[: r :]`** (łącznik, ang. _splice_) — operacja odwrotna: zamienia wartość `std::meta::info` z powrotem na kod, o ile `r` jest znane w czasie kompilacji.

```cpp
#include <meta>      // nagłówek biblioteki refleksji (std::meta)
#include <iostream>

int main()
{
    constexpr std::meta::info r = ^^int;   // r "opisuje" typ int

    [:r:] liczba = 5;                      // to samo, co: int liczba = 5;
    typename [:r:] inna = 7;               // w kontekstach zależnych od szablonu trzeba dodać typename

    std::cout << liczba + inna << "\n";    // 12
}
```

Łącznik występuje w kilku odmianach — zależnie od tego, co ma „wrócić” do kodu: `[:r:]` (wyrażenie lub typ), `typename [:r:]` (typ w szablonie), `template [:r:]` (szablon), a także `obiekt.[:r:]` (dostęp do składowej wskazanej przez `r`).

> **Uwaga:** typ `std::meta::info` istnieje wyłącznie w czasie kompilacji (jest to tzw. typ _consteval-only_) — nie da się go zapisać do pliku, zwrócić z funkcji, która działa w czasie wykonania, ani trzymać w zwykłej zmiennej. Wszystkie funkcje, które go używają, muszą być `consteval` lub `constexpr` i wykonywać się w czasie kompilacji.

##### Zadawanie pytań: nagłówek `<meta>`

Nagłówek `<meta>` zawiera funkcje działające na wartościach `std::meta::info`. Najczęściej używane:

* `identifier_of(r)` — nazwa bytu jako `std::string_view` (np. `"Czerwony"`, `"x"`),
* `display_string_of(r)` — czytelny opis dowolnego bytu (także typów bez nazwy),
* `type_of(r)` — typ zmiennej lub składowej,
* `enumerators_of(r)` — elementy wyliczenia (ang. _enumerators_),
* `nonstatic_data_members_of(r, kontekst)` — niestatyczne pola klasy,
* `members_of(r, kontekst)`, `bases_of(r, kontekst)` — wszystkie składowe i klasy bazowe,
* `is_type(r)`, `is_enum_type(r)`, `is_public(r)` … — pytania „czy…?”,
* `substitute(szablon, {argumenty…})` — instancjacja szablonu z argumentami podanymi jako wartości `info`,
* `reflect_constant(wartosc)` i `extract<T>(r)` — zamiana zwykłej wartości na `info` i odwrotnie.

Funkcje wypisujące składowe wymagają dodatkowo **kontekstu dostępu** (`std::meta::access_context`), który mówi, z jakiego miejsca „patrzymy” na klasę — a więc które składowe wolno zobaczyć. `access_context::current()` oznacza „tak, jak widzi je kod w tym miejscu” (pola prywatne dla innych klas pozostaną ukryte), a `access_context::unchecked()` — „pomiń kontrolę dostępu”. Nieprawidłowe użycie (np. `enumerators_of` na czymś, co nie jest wyliczeniem) powoduje błąd w czasie kompilacji.

##### Przykład 1: nazwa wartości wyliczenia

Funkcja poniżej zastępuje ręcznie pisany `switch` i działa dla **każdego** wyliczenia:

```cpp
#include <meta>
#include <string>
#include <type_traits>

template <typename E>
    requires std::is_enum_v<E>
constexpr std::string wyliczenie_na_napis(E wartosc)
{
    // enumerators_of zwraca std::vector<info> istniejący tylko w czasie kompilacji;
    // std::define_static_array kopiuje go do pamięci statycznej, żeby można było po nim iterować
    template for (constexpr auto element : std::define_static_array(std::meta::enumerators_of(^^E)))
    {
        if (wartosc == [:element:])                          // [:element:] to wartość tego elementu
        {
            return std::string(std::meta::identifier_of(element));   // jego nazwa jako napis
        }
    }
    return "<nieznany>";                                     // wartość spoza wyliczenia
}

enum class Kolor { Czerwony, Zielony, Niebieski };

static_assert(wyliczenie_na_napis(Kolor::Zielony) == "Zielony");   // działa nawet w czasie kompilacji
```

Pętla `template for` jest opisana w następnej sekcji. Po dodaniu kolejnego elementu do `Kolor` funkcja nie wymaga zmian.

##### Przykład 2: wypisanie pól struktury

```cpp
#include <meta>
#include <iostream>

template <typename T>
void wypisz_pola(const T& obiekt)
{
    // kontekst: "widzimy tyle, ile widzi ta funkcja" — czyli tylko pola publiczne
    constexpr auto kontekst = std::meta::access_context::current();

    template for (constexpr auto pole : std::define_static_array(
                      std::meta::nonstatic_data_members_of(^^T, kontekst)))
    {
        // identifier_of(pole) — nazwa pola, obiekt.[:pole:] — jego wartość
        std::cout << std::meta::identifier_of(pole) << " = " << obiekt.[:pole:] << "\n";
    }
}

struct Punkt
{
    int x;
    int y;
    double waga;
};

int main()
{
    wypisz_pola(Punkt{3, 7, 0.5});   // wypisze: x = 3, y = 7, waga = 0.5 (każde w osobnej linii)
}
```

Ten sam szablon obsłuży każdą inną strukturę — bez makr i bez ręcznego wymieniania pól.

##### Generowanie nowego kodu

Refleksja nie służy tylko do czytania. Funkcja `std::meta::define_aggregate` potrafi **dokończyć definicję klasy** na podstawie listy opisów pól (`std::meta::data_member_spec`), a nowe bloki `consteval { … }` pozwalają wywołać taki kod w trakcie kompilacji w miejscu, w którym trzeba coś wygenerować. Dzięki temu można na przykład z opisu pól zbudować strukturę o innym układzie (wariant „tablica struktur → struktura tablic”) czy typ pośredniczący. To zaawansowane zastosowanie — dla większości programistów najważniejsze są funkcje pytające, pokazane wyżej.

##### Adnotacje `[[= wyrażenie]]`

Do deklaracji można dołączyć **adnotację** — dowolną wartość stałą zapisaną jako `[[= wartosc]]` — a potem odczytać ją przez refleksję (`std::meta::annotations_of`). Pozwala to opisywać pola metadanymi, które wykorzystają inne fragmenty kodu (np. serializacja):

```cpp
struct Opis
{
    const char* tekst;       // dowolna, ale stała wartość
};

struct Ustawienia
{
    [[= Opis{"numer portu nasłuchu"}]] int port;     // adnotacja dołączona do pola "port"
    [[= Opis{"limit czasu w sekundach"}]] int limit;
};
// Odczyt: std::meta::annotations_of(^^Ustawienia::port) zwraca listę adnotacji pola,
// a std::meta::extract<Opis>(adnotacja) wyciąga z niej wartość typu Opis.
```

Adnotacje nie są atrybutami w rozumieniu sekcji „Atrybuty” — nie zmieniają zachowania kompilatora, a jedynie niosą dane.

##### Ograniczenia

* Refleksja działa na poziomie **deklaracji** — pozwala zbadać pola, funkcje składowe, typy; nie pozwala „zajrzeć” do ciała funkcji.
* Wszystko dzieje się w czasie kompilacji, więc intensywne użycie wydłuża kompilację (nagłówek `<meta>` jest też duży).
* To pierwsza wersja mechanizmu — komitet spodziewa się dalszych uzupełnień w C++29 (m.in. szersze generowanie kodu).
* W starszych standardach najbliższym odpowiednikiem były makra X-macro i własne generatory kodu, które po refleksji tracą sens.

***

#### (C++26): `template for` — pętla po elementach w czasie kompilacji

W programowaniu z szablonami często trzeba zrobić coś **dla każdego elementu** zestawu o różnych typach — krotki, paczki parametrów, pól struktury. Zwykła pętla `for` się do tego nie nadaje, bo zmienna pętli ma w każdym obiegu ten sam typ. W C++11–C++23 trzeba było sięgać po rekurencję szablonów, `std::index_sequence` albo wyrażenia składane (ang. _fold expressions_). C++26 dodaje do tego wprost **instrukcję rozwijaną** (ang. _expansion statement_): `template for`. Kompilator „rozwija” ciało pętli — tworzy jego osobną kopię dla każdego elementu, każda z własnym typem zmiennej:

```cpp
#include <iostream>
#include <tuple>
#include <string>

void wypisz_krotke(const std::tuple<int, double, std::string>& krotka)
{
    // Ciało pętli jest generowane trzy razy: element ma kolejno typ int, double i std::string.
    template for (const auto& element : krotka)
    {
        std::cout << element << "\n";
    }
}
```

Można też „rozwinąć” listę wyrażeń zapisaną w nawiasach klamrowych albo paczkę parametrów szablonu:

```cpp
template <typename... Typy>
void wypisz_wszystko(const Typy&... argumenty)
{
    template for (const auto& a : {argumenty...})    // rozwinięcie listy wyrażeń (każde może mieć inny typ)
    {
        std::cout << a << " ";
    }
    std::cout << "\n";
}

// wypisz_wszystko(1, 2.5, "ala") — wypisze: 1 2.5 ala
```

Zasady:

* zakres może być krotką (lub czymś, co daje się rozłożyć jak w wiązaniach strukturalnych, np. strukturą), tablicą o znanym rozmiarze, listą wyrażeń w `{ … }` albo zakresem znanym w czasie kompilacji — jak w przykładzie z refleksji (`std::define_static_array(…)`),
* zmienna pętli może być `constexpr` (`template for (constexpr auto e : …)`) — wtedy jest wartością stałą w każdej kopii ciała, co pozwala użyć jej np. jako łącznika refleksji `[:e:]`,
* w ciele można używać `break` i `continue`; `break` przerywa wtedy rozwijanie dalszych kopii,
* to konstrukcja czasu kompilacji: ciała nie da się „wyłączyć” w czasie wykonania, a liczba obiegów jest ustalona z góry.

Różnica względem `if constexpr` (C++17): `if constexpr` wybiera jedną z dwóch gałęzi, a `template for` powtarza ciało dla każdego elementu.

> **Dostępność:** GCC 16 (od wersji 16.1, kwiecień 2026) — dostępne w `-std=c++26`.

***

#### (C++26): Kontrakty (contracts)

**Kontrakt** to zapis w kodzie warunków, jakie funkcja przyjmuje od wywołującego (**warunek wstępny**, ang. _precondition_) i jakie gwarantuje po zakończeniu (**warunek końcowy**, ang. _postcondition_), oraz warunków w środku funkcji (**asercja**).

##### Dlaczego nie wystarczał `assert`?

W C++03 jedynym standardowym narzędziem było makro `assert` z `<cassert>`. Miało ono kilka wad: jest to makro (nie widzi go żadne narzędzie, które czyta tylko deklaracje), znika po zdefiniowaniu `NDEBUG` (zwykle w wersji produkcyjnej), nie jest częścią **interfejsu** funkcji (czytelnik nagłówka nie widzi warunków) i nie pozwala zdecydować, co ma się zdarzyć po naruszeniu — zawsze kończy program. Kontrakty to rozwiązanie wbudowane w język.

##### Składnia: `pre`, `post` i `contract_assert`

```cpp
#include <cmath>

// pre(...)  — warunek wstępny: sprawdzany przed wejściem do funkcji
// post(w : ...) — warunek końcowy: sprawdzany po zwróceniu wyniku; "w" to nazwa zwracanej wartości
double pierwiastek(const double x)
    pre(x >= 0.0)
    post(wynik : wynik >= 0.0);

double pierwiastek(const double x)       // definicja (warunki z deklaracji obowiązują także tutaj)
{
    double wynik = std::sqrt(x);

    contract_assert(wynik == wynik);     // asercja wewnątrz funkcji: wynik nie jest NaN
    return wynik;
}
```

* `pre(warunek)` i `post(nazwa : warunek)` zapisuje się **w deklaracji** funkcji, po jej sygnaturze — dzięki temu są widoczne dla użytkownika, nawet jeśli nie widzi on ciała funkcji,
* `contract_assert(warunek);` to instrukcja, którą wstawia się w ciele funkcji; zastępuje `assert` i — w przeciwieństwie do niego — nie jest makrem,
* parametr przekazany przez wartość, użyty w warunku końcowym, musi być zadeklarowany jako `const` (żeby ciało funkcji nie mogło go zmienić przed sprawdzeniem),
* warunek nie powinien mieć skutków ubocznych: kompilator może go sprawdzić raz, kilka razy lub wcale (zależnie od wybranego trybu).

##### Co się dzieje po naruszeniu? Cztery semantyki

Program nie „wie” w kodzie, jak ma być sprawdzany kontrakt — wybiera to **kompilacja** (opcje kompilatora), osobno dla całego programu lub jego części. Dostępne są cztery tryby (ang. _evaluation semantics_):

| Tryb            | Sprawdza warunek? | Po naruszeniu                                                             |
| --------------- | ----------------- | ------------------------------------------------------------------------- |
| `ignore`        | nie               | nic (warunek traktowany jak komentarz, ale musi poprawnie się kompilować) |
| `observe`       | tak               | wywołuje **funkcję obsługi naruszenia** i **kontynuuje** wykonanie        |
| `enforce`       | tak               | wywołuje funkcję obsługi i **kończy program** (`std::abort`)              |
| `quick_enforce` | tak               | **natychmiast** kończy program, bez wywołania funkcji obsługi             |

Funkcja obsługi to zwykła funkcja globalna, którą program może sam dostarczyć:

```cpp
#include <contracts>
#include <iostream>

// Zastępuje domyślną obsługę naruszeń; wywoływana w trybach observe i enforce
void handle_contract_violation(const std::contracts::contract_violation& naruszenie)
{
    // obiekt opisuje naruszenie: m.in. tekst warunku, miejsce w kodzie i użyty tryb
    std::cerr << "Naruszono kontrakt: " << naruszenie.comment() << "\n";
}
```

(Funkcja musi nazywać się dokładnie `handle_contract_violation` i leżeć w globalnej przestrzeni nazw; w GCC 16 wystarczy ją zdefiniować.)

W GCC 16 kontrakty włącza się opcjami `-std=c++26 -fcontracts`, a tryb wybiera np. `-fcontract-evaluation-semantic=enforce`.

##### Kiedy używać?

* `pre` — dla błędów **wywołującego** (np. indeks poza zakresem, wskaźnik zerowy),
* `post` — dla błędów **funkcji** (np. wynik, który nigdy nie powinien być ujemny),
* `contract_assert` — dla założeń w środku algorytmu.

Kontrakty nie zastępują obsługi błędów, których można się spodziewać (nieprawidłowe dane od użytkownika, brak pliku) — te nadal należą do wyjątków lub zwracanych kodów błędów. Kontrakt opisuje **błąd programisty**: sytuację, której w poprawnym programie nie powinno być.

##### Kontrowersje i status

Kontrakty były najbardziej sporną funkcją C++26: dyskusja trwała kilka lat, a w październiku 2026 pierwsze głosowanie ISO nad całym standardem zakończyło się odrzuceniem, przede wszystkim z ich powodu. W listopadzie komitet **zostawił kontrakty w C++26** (głosowanie 111–9–8) i dodał m.in. możliwość oznaczenia pojedynczego kontraktu jako **zawsze egzekwowanego** (P4451R2), niezależnie od wybranego trybu kompilacji. Na dzień pisania tego poradnika kontrakty obsługuje tylko GCC 16; ostateczna publikacja normy ISO jest jeszcze przed nami, więc szczegóły mogą się jeszcze nieznacznie zmienić.

***

### Ulepszenia funkcjonalności języka

Te funkcje pozwalają językowi robić rzeczy, które wcześniej były niemożliwe, bardzo rozwlekłe lub wymagały nieprzenośnych bibliotek.

#### Szablony wariadyczne (Variadic templates)

W C++03 jedynym sposobem na napisanie funkcji przyjmującej dowolną liczbę argumentów były **funkcje wariadyczne w stylu C** (`...` + `va_list`, `va_arg`, `va_start`). Były one bardzo niebezpieczne – brak sprawdzania typów, łatwe błędy, problemy z alignmentem i niezdefiniowane zachowanie przy złym użyciu.

C++11 wprowadza **szablony wariadyczne** – mechanizm, który pozwala szablonom (zarówno klasom, jak i funkcjom) przyjmować **zmienną liczbę parametrów** w sposób **w pełni bezpieczny typowo**.

##### Podstawowa składnia

```cpp
template <typename... Args>        // Args...  – "parameter pack" (paczka parametrów)
void mojaFunkcja(Args... args)     // args...  – paczka argumentów
{
    // ...
}
```

`typename... Args` oznacza „dowolna liczba dowolnych typów”.

Z paczkami parametrów związane są dwa zapisy:

* `sizeof...(Args)` — liczba elementów paczki (stała czasu kompilacji; działa też dla paczki argumentów, np. `sizeof...(args)`),
* `wzorzec...` — **rozwinięcie paczki** (ang. _pack expansion_): wzorzec stojący przed `...` jest powtarzany dla każdego elementu paczki, a wyniki są rozdzielane przecinkami.

```cpp
// Dowolna funkcja, która przyjmuje takie argumenty (tylko na potrzeby przykładu).
template <typename... Typy>
void przyjmij(Typy...) {}

template <typename... Args>
void pokaz(Args... args)
{
    // Liczba elementów paczki — znana w czasie kompilacji.
    constexpr std::size_t ile = sizeof...(Args);

    // Rozwinięcie wzorca 'args':
    // dla pokaz(1, 2, 3) powstaje przyjmij(1, 2, 3).
    przyjmij(args...);

    // Wzorcem może być dowolne wyrażenie zawierające paczkę:
    // dla pokaz(1, 2, 3) powstaje przyjmij(1 * 2, 2 * 2, 3 * 2).
    przyjmij((args * 2)...);
}
```

***

##### Prosty przykład – bezpieczna funkcja wypisująca dowolną liczbę argumentów

```cpp
#include <iostream>

void print() 
{
    std::cout << std::endl;                    // przypadek bazowy (0 argumentów)
}

template <typename T, typename... Args>
void print(T first, Args... rest)
{
    std::cout << first << " ";
    print(rest...);                            // rekurencyjne wywołanie z resztą argumentów
}

int main()
{
    print(42, 3.14, "C++11", 'x', "jest super"); // działa z różnymi typami
}
```

**Uwaga:** Funkcja _print_ używa **rekurencji szablonów** (kompilator tworzy kolejne wersje funkcji, za każdym razem z jednym argumentem mniej – aż dojdzie do wersji z zeroma argumentami).

Dzięki temu mechanizmowi kompilator w czasie kompilacji generuje kod dla każdej kombinacji typów i liczby argumentów. Wszystko jest sprawdzane typowo, w czasie kompilacji, a programista nie musi ręcznie wyciągać argumentów za pomocą niebezpiecznych makr (`va_arg`).

To jedna z najważniejszych zmian w C++11, która ogromnie ułatwiła pisanie elastycznych i bezpiecznych bibliotek.

***

##### Dlaczego to jest duża zmiana?

* **Bezpieczeństwo typów** – kompilator wie dokładnie, jakie typy przekazujesz.
* **Brak rzutowań** i ręcznego wyciągania argumentów przez `va_arg`.
* Umożliwia tworzenie bardzo elastycznych bibliotek (np. `std::tuple`, `std::make_shared`, `std::thread`, formatowanie tekstu itp.).
* Działa zarówno dla funkcji, jak i dla klas szablonowych (`std::tuple<int, double, std::string>` to właśnie szablon wariadyczny).

W praktyce w C++11 najczęściej spotykasz je w **formie rekurencyjnej** (jak powyżej), czyli takiej, w której funkcja szablonowa wywołuje samą siebie, stopniowo rozpakowując parameter pack — to podstawowy wzorzec, który warto zrozumieć na początku.

Przykład:

```cpp
// Przypadek bazowy: funkcja przyjmuje tylko JEDEN argument.
// Gdy rekurencja "zje" wszystkie pozostałe parametry, trafiamy tutaj.
template<typename T>
void print(const T& t)
{
    std::cout << t << "\n";   // wypisz ostatni element i zakończ
}

// Wersja rekurencyjna: funkcja przyjmuje CO NAJMNIEJ dwa argumenty.
// T = pierwszy argument
// Ts... = pozostałe argumenty (parameter pack)
template<typename T, typename... Ts>
void print(const T& t, const Ts&... ts)
{
    std::cout << t << "\n";   // wypisz pierwszy element

    // Wywołanie rekurencyjne:
    // - pierwszy element został wypisany,
    // - więc przekazujemy dalej TYLKO pozostałe argumenty (ts...)
    //
    // Za każdym wywołaniem parameter pack staje się coraz krótszy:
    //   print(1, 2, 3)
    //     → print(2, 3)
    //         → print(3)
    //             → przypadek bazowy
    
    print(ts...); // rekurencja na reszcie
}
```

***

##### Uzupełnienie (C++17): wyrażenia składane (fold expressions)

W C++11/14 rozwijanie paczki parametrów wymagało rekurencji szablonów (jak w przykładzie z `print` powyżej). C++17 wprowadza **wyrażenia fold**, które pozwalają zastosować operator do całej paczki bez rekurencji:

```cpp
template <typename... Args>
auto suma(Args... args)
{
    return (args + ...); // fold po operatorze +
}

suma(1, 2, 3, 4); // 10
```

Cztery formy wyrażeń fold (`op` to dowolny operator binarny, `e` to wartość początkowa):

* `(pack op ...)` — prawostronne fold bez wartości początkowej,
* `(... op pack)` — lewostronne fold bez wartości początkowej,
* `(pack op ... op e)` — prawostronne fold z wartością początkową,
* `(e op ... op pack)` — lewostronne fold z wartością początkową.

Przykład z wartością początkową (bezpieczny dla pustej paczki):

```cpp
template <typename... Args>
auto suma(Args... args)
{
    return (0 + ... + args); // lewostronne fold, wartość początkowa 0
}

suma(); // 0 — działa dla pustej paczki
```

**Pusta paczka.** Wyrażenie fold bez wartości początkowej jest dla pustej paczki dozwolone tylko dla trzech operatorów: `&&` (wynik `true`), `||` (wynik `false`) oraz `,` (wynik `void()`). Dla pozostałych operatorów to błąd kompilacji — dlatego pierwsza wersja `suma()` powyżej nie skompiluje się dla wywołania `suma()`.

Fold jest też wygodny do wypisywania argumentów (zastępuje rekurencyjne `print`):

```cpp
template <typename... Args>
void wypisz(const Args&... args)
{
    // Rozwija się do: ((std::cout << a1) << a2) << a3 ...
    (std::cout << ... << args) << '\n';
}
```

Wyrażenia fold eliminują potrzebę pisania przypadku bazowego dla wielu prostych operacji na paczkach parametrów.

##### Uzupełnienie (C++26): indeksowanie paczek

Do C++23 dostęp do **n-tego** elementu paczki parametrów szablonu wymagał obejść: rekurencji, `std::tuple_element_t` albo opakowania argumentów w krotkę i użycia `std::get`. C++26 pozwala po prostu zapisać `nazwa...[indeks]`:

```cpp
// Pierwszy argument paczki (dla wartości) — indeks musi być stałą czasu kompilacji
template <typename... Typy>
auto pierwszy(Typy... argumenty)
{
    return argumenty...[0];                 // C++26: wartość pierwszego argumentu
}

// Ostatni typ paczki (dla typów)
template <typename... Typy>
using Ostatni = Typy...[sizeof...(Typy) - 1];

static_assert(std::is_same_v<Ostatni<int, double, char>, char>);   // ostatnim typem jest char
```

Indeksowanie działa zarówno na paczkach wartości (`argumenty...[i]`), jak i typów (`Typy...[i]`); użycie indeksu spoza zakresu to błąd kompilacji. Zapis `decltype(argumenty...[0])` daje typ pierwszego elementu.

##### Uzupełnienie (C++26): `friend` dla paczek

Klasa może zaprzyjaźnić od razu wszystkie typy z paczki parametrów szablonu — wcześniej trzeba było wypisywać je po jednym:

```cpp
template <typename... Przyjaciele>
class Skarbiec
{
    int sekret_ = 42;

    friend Przyjaciele...;     // C++26: wszystkie typy z paczki są przyjaciółmi klasy Skarbiec
};

class Straznik
{
public:
    int zajrzyj(const Skarbiec<Straznik>& s)
    {
        return s.sekret_;      // dostęp do pola prywatnego dozwolony
    }
};
```

***

#### Nowe literały napisowe

> **Przypomnienie:** Literały to dosłowne wartości wpisane bezpośrednio w kodzie. Czyli wszystko, co widać w kodzie jako stałą wartość, a nie nazwę zmiennej, wyrażenie czy wynik obliczeń: `42` – literał liczbowy (int), `'A'` – literał znakowy (char), `"tekst"` – literał napisowy (string) itp.

**W C++03 istniały tylko dwa rodzaje literałów napisowych:**

1. `"tekst"` → tablica zakończona znakiem null typu `const char[]`,
2. `L"tekst"` → tablica zakończona znakiem null typu `const wchar_t[]`, gdzie `wchar_t` jest znakiem szerokim o **niezdefiniowanym rozmiarze i semantyce**.

Żaden z tych literałów **nie obsługiwał**:

* UTF‑8,
* UTF‑16,
* UTF‑32,
* ani żadnego innego kodowania Unicode.

**C++11 wprowadza obsługę trzech kodowań Unicode:**

* UTF‑8,
* UTF‑16,
* UTF‑32.

Dodatkowo:

* definicja typu `char` została zmieniona tak, aby **gwarantować**, że ma co najmniej rozmiar potrzebny do przechowywania ośmiobitowego kodowania UTF‑8,

* dodano typy:

  * `char16_t` — przeznaczony do przechowywania UTF‑16,
  * `char32_t` — przeznaczony do przechowywania UTF‑32.

**Tworzenie literałów napisowych dla każdego kodowania:**

```cpp
u8"Jestem napisem UTF-8."
u"To jest napis UTF-16."
U"To jest napis UTF-32."
```

Typy:

* `u8"..."` → `const char[]`,
* `u"..."` → `const char16_t[]`,
* `U"..."` → `const char32_t[]`.

**Wstawianie punktów kodowych Unicode:**

```cpp
u8"To jest znak Unicode: \u2018."
u"To jest większy znak Unicode: \u2018."
U"To jest znak Unicode: \U00002018."
```

**Zasady:**

* po `\u` muszą wystąpić **dokładnie 4** cyfry szesnastkowe (16‑bitowy punkt kodowy Unicode, bez `0x`),
* po `\U` muszą wystąpić **dokładnie 8** cyfr szesnastkowych (32‑bitowy punkt kodowy Unicode),
* można wstawiać tylko **poprawne** punkty kodowe,
* zakres U+D800–U+DFFF jest **zabroniony**, ponieważ jest zarezerwowany dla par surogatów UTF‑16.

##### Uzupełnienie (C++17): literały znakowe UTF-8

C++11 wprowadził literały napisowe UTF-8 (`u8"..."`), ale nie miał odpowiednika dla pojedynczych znaków. C++17 dodaje literały znakowe UTF-8:

```cpp
char c = u8'a'; // znak ASCII / Basic Latin w kodowaniu UTF-8
```

Ze względu na to, że `char` ma jeden bajt, literały `u8'x'` mogą przechowywać wyłącznie znaki z zakresu **Basic Latin** (ASCII, U+0000–U+007F) oraz kody sterujące C0. Próba użycia znaku spoza tego zakresu jest błędem kompilacji.

Głównym celem jest spójność z literałami napisowymi: skoro istnieje `u8"tekst"`, powinno istnieć też `u8'x'`.

***

##### Uzupełnienie (C++17): szestnastkowe literały zmiennoprzecinkowe

C++17 dodaje możliwość zapisu liczb zmiennoprzecinkowych w systemie szesnastkowym, analogicznie do składni z języka C99:

```cpp
double d = 0x1.8p+1; // 1.5 × 2¹ = 3.0
float  f = 0x0.4p-2; // 0.25 × 2⁻² = 0.0625
```

Format: `0x<mantysa_hex>p<wykładnik_dziesiętny>`, gdzie:

* `p` oddziela mantysę od wykładnika (potęga dwójki, nie dziesiątki),
* wykładnik jest zawsze dziesiętny i obowiązkowy.

Zalety: zapis heksadecymalny (szestnastkowy) pozwala zapisać dokładną reprezentację binarną liczby zmiennoprzecinkowej bez zaokrągleń wynikających z konwersji dziesiętno-binarnej. Przydatne w kodzie niskopoziomowym i przy pracy z IEEE 754.

***

##### Uzupełnienie (C++20): typ `char8_t`

Przed C++20 literały napisowe UTF-8 (`u8"..."`) miały typ `const char[]` — taki sam jak zwykłe napisy, co uniemożliwiało rozróżnienie ich na poziomie systemu typów.

C++20 wprowadza nowy typ `char8_t` — 8-bitowy typ bez znaku przeznaczony wyłącznie do przechowywania jednostek kodowych UTF-8:

```cpp
char8_t c = u8'a';           // C++20: typ char8_t (nie char)
const char8_t* s = u8"ala";  // C++20: typ const char8_t[] (nie const char[])
```

`char8_t` jest odrębnym typem — nie jest aliasem `unsigned char` ani `char`. Pozwala to przeciążać funkcje osobno dla `char` i `char8_t`:

```cpp
void wypisz(const char* s);      // napisy w kodowaniu systemowym
void wypisz(const char8_t* s);   // napisy UTF-8
```

> **Uwaga:** zmiana ta jest **łamiąca** względem C++17 — kod przypisujący `u8"..."` do `const char*` nie kompiluje się w C++20. Wymaga rzutowania lub zmiany typu zmiennej.

***

##### Surowe literały napisowe (raw string literals)

C++11 dodaje surowe literały napisowe:

```cpp
R"(Dane napisu \ Różne rzeczy " )"
R"delimiter(Dane napisu \ Różne rzeczy " )delimiter"
```

Zasady:

* wszystko między `"( ... )"` jest częścią napisu,

* znaki `"` i `\` **nie wymagają uciekania** („Uciekanie” ang. _escaping_ - to poprzedzenie znaku backslashem '\\', aby kompilator nie potraktował go jako elementu składni),

* w wersji z delimiterem:

  * napis zaczyna się od `R"delimiter(`,
  * kończy się na `)delimiter"`,
  * `delimiter` może mieć do 16 znaków,
  * nie może zawierać spacji, znaków sterujących, `(`, `)` ani `\`,
  * dzięki delimiterowi można mieć w napisie sekwencję `)"`.

Przykład z oryginału:

```cpp
R"delimiter("(a-z)")delimiter"
```

jest równoważne:

```cpp
"\"(a-z)\""
```

Surowe literały można łączyć z Unicode:

```cpp
u8R"XXX(Jestem „surowym UTF-8” napisem.)XXX"
uR"*(To jest „surowy UTF-16” napis.)*"
UR"(To jest „surowy UTF-32” napis.)"
```

***

##### (C++23): sekwencje ucieczki i kodowanie znaków

C++23 porządkuje zapis znaków specjalnych w literałach oraz kodowanie plików źródłowych.

**Sekwencje z klamrami (delimited escape sequences).** Dotychczasowe `\x41` było „chciwe” — pochłaniało wszystkie kolejne cyfry szesnastkowe, więc `"\x41bc"` oznaczało jeden znak o kodzie `0x41bc`. Nowa składnia z klamrami jasno wyznacza koniec liczby:

```cpp
const char* a = "\x{41}bc";           // 'A', a po nim zwykłe 'b' i 'c'
const char* b = "\o{101}";            // 'A' zapisane ósemkowo
const char32_t* c = U"\u{1F600}";     // znak Unicode o kodzie 0x1F600 (emotikona)
```

**Znaki Unicode po nazwie (`\N{...}`).** Znak można wskazać oficjalną nazwą z Unicode:

```cpp
const char8_t* d = u8"\N{LATIN SMALL LETTER A WITH OGONEK}";   // „ą”
```

**Pozostałe zmiany:**

* **UTF-8 jako kodowanie plików źródłowych** — implementacje muszą obsługiwać UTF-8 jako przenośne kodowanie kodu źródłowego, a zbiór znaków źródła jest oparty na Unicode, więc znaki spoza ASCII w literałach i komentarzach mają jednoznaczne znaczenie (kompilatory nadal mogą wymagać odpowiedniej opcji, np. `/utf-8` w MSVC),
* **identyfikatory według UAX #31** — nazwy zmiennych i funkcji mogą zawierać litery z różnych alfabetów według reguł Unicode (`XID_Start` / `XID_Continue`), np. polskie znaki w nazwach (w przykładach tego poradnika nazwy zostały jednak napisane bez polskich znaków, dla przenośności),
* **tablica `char` z literału `u8`** — poprawne jest `char napis[] = u8"ala";` (od C++20 `u8"..."` ma typ `const char8_t[]`, co wcześniej utrudniało takie przypisanie),
* **`wchar_t`** — wymagania wobec tego typu dopasowano do praktyki kompilatorów.

***

#### Literały definiowane przez użytkownika (user‑defined literals)

C++03 udostępniał pewną liczbę literałów. Na przykład zapis `12.5` jest literałem typu `double` o wartości 12.5. Dodanie sufiksu `f`, jak w `12.5f`, tworzy wartość typu `float` o tej samej wartości.

Sufiksy literałów w C++03 są **sztywno określone przez standard** — programista **nie może** tworzyć własnych modyfikatorów literałów.

C++11 to zmienia: pozwala użytkownikowi definiować **własne sufiksy literałów**, które tworzą obiekty na podstawie znaków występujących w literałach.

##### Surowe i przetworzone literały (raw vs cooked literals)

C++11 rozdziela przetwarzanie literałów na dwa etapy:

* **raw literal** — surowa sekwencja znaków określonego typu,
* **cooked literal** — wartość po interpretacji przez kompilator.

Przykłady:

* literał `1234` raw → `'1','2','3','4'` cooked → liczba całkowita `1234`

* literał `0xA` raw → `'0','x','A'` cooked → liczba `10`

Literały mogą być rozszerzane zarówno w formie raw, jak i cooked — **z wyjątkiem literałów napisowych**, które mogą być przetwarzane tylko w formie cooked, ponieważ prefiksy (`u8`, `u`, `U`, `L`) zmieniają znaczenie i typ znaków.

***

##### Zasady dotyczące sufiksów użytkownika

* wszystkie literały definiowane przez użytkownika są **sufiksami**,
* **nie można** definiować prefiksów,
* wszystkie sufiksy zaczynające się od czegokolwiek poza `_` są **zarezerwowane przez standard**,
* dlatego każdy sufiks użytkownika **musi zaczynać się od `_`**.

***

##### Literały użytkownika w formie raw (`operator""`)

Literały przetwarzające surową formę definiuje się przez `operator""`.

Przykład:

```cpp
OutputType operator""_mysuffix(const char* literal_string)
{
    // zakładamy, że OutputType ma konstruktor przyjmujący const char*
    OutputType ret(literal_string);
    return ret;
}

OutputType some_variable = 1234_mysuffix;
// zakładamy, że OutputType ma metodę get_value() zwracającą double
assert(some_variable.get_value() == 1234.0);
```

Instrukcja:

```cpp
OutputType some_variable = 1234_mysuffix;
```

wywołuje funkcję literału użytkownika. Przekazywany jest do niej C‑string `"1234"` — czyli z terminatorem `\0`.

***

##### Alternatywny mechanizm: szablony wariadyczne dla raw literals

Można też przetwarzać literały raw za pomocą **szablonów wariadycznych**:

```cpp
template <char...>
OutputType operator""_tuffix();

OutputType some_variable = 1234_tuffix;
OutputType another_variable = 2.17_tuffix;
```

To instancjuje funkcję jako:

```cpp
operator""_tuffix<'1','2','3','4'>()
```

W tej formie:

* **nie ma** znaku `\0` na końcu,

* celem jest umożliwienie użycia `constexpr`,

* dzięki temu kompilator może przetworzyć literał **w całości w czasie kompilacji**, pod warunkiem, że:

  * `OutputType` jest `constexpr`‑konstruktywny i kopiowalny,
  * funkcja literału jest `constexpr`.

***

##### Literały przetworzone (cooked) dla liczb

Dla literałów liczbowych, literał przetworzony (cooked literal) ma typ:

* `unsigned long long` — dla literałów całkowitych,
* `long double` — dla literałów zmiennoprzecinkowych.

Uwaga: Nie ma potrzeby obsługi typów całkowitych ze znakiem, bo znak `-` jest operatorem unarnym, a nie częścią literału.

Przykład:

```cpp
OutputType operator""_suffix(unsigned long long);
OutputType operator""_suffix(long double);

OutputType some_variable = 1234_suffix;      // Używa przeciążenia 'unsigned long long'.
OutputType another_variable = 3.1416_suffix; // Używa przeciążenia 'long double'.
```

***

##### Literały użytkownika dla napisów

Dla literałów napisowych używa się przeciążeń:

```cpp
OutputType operator""_ssuffix(const char* string_values, size_t num_chars);
OutputType operator""_ssuffix(const wchar_t* string_values, size_t num_chars);
OutputType operator""_ssuffix(const char16_t* string_values, size_t num_chars);
OutputType operator""_ssuffix(const char32_t* string_values, size_t num_chars);
// C++20: dodatkowo przeciążenie dla literałów u8"..." (typ const char8_t[]):
OutputType operator""_ssuffix(const char8_t* string_values, size_t num_chars);

OutputType some_variable = "1234"_ssuffix;   // const char*
OutputType some_variable = u8"1234"_ssuffix; // const char* (C++11–17); od C++20: const char8_t*
OutputType some_variable = L"1234"_ssuffix;  // const wchar_t*
OutputType some_variable = u"1234"_ssuffix;  // const char16_t*
OutputType some_variable = U"1234"_ssuffix;  // const char32_t*
```

W C++11/14/17 nie istnieje alternatywna forma szablonowa dla literałów napisowych (forma szablonowa jest dostępna tylko dla literałów liczbowych). Literały znakowe działają analogicznie.

> **C++20:** dodano szablon operatora literału przyjmujący **napis jako parametr szablonu** (klasa literalna jako parametr nietypowy szablonu — ang. _class type as non-type template parameter_):
>
> ```cpp
> #include <algorithm>
> #include <cstddef>
>
> // Klasa literalna przechowująca tekst — może być parametrem szablonu.
> template <std::size_t N>
> struct StalyNapis
> {
>     char znaki[N];
>
>     constexpr StalyNapis(const char (&zrodlo)[N])
>     {
>         std::copy_n(zrodlo, N, znaki);
>     }
> };
>
> // Operator literału: napis trafia do parametru szablonu, więc jest dostępny w czasie kompilacji.
> template <StalyNapis napis>
> constexpr auto operator""_sn()
> {
>     return napis;
> }
>
> constexpr auto s = "abc"_sn; // C++20
> ```

***

##### (C++14): standardowe literały użytkownika

C++11 zdefiniował mechanizm literałów użytkownika, ale sama biblioteka standardowa nie dostarczała żadnych gotowych sufiksów. C++14 wprowadza pierwsze **standardowe literały**, dostępne bez dodatkowych definicji:

**1. Literały napisowe (`"s"`)**

Tworzą odpowiednie typy `std::basic_string`:

```cpp
using namespace std::string_literals;

auto napis = "hello world"s; // std::string
```

**2. Literały czasu (`h`, `min`, `s`, `ms`, `us`, `ns`)**

Tworzą obiekty `std::chrono::duration`:

```cpp
using namespace std::chrono_literals;

auto czas = 60s; // std::chrono::seconds
```

**3. Literały liczb zespolonych (`if`, `i`, `il`)**

Tworzą obiekty `std::complex<float>`, `std::complex<double>`, `std::complex<long double>`:

```cpp
using namespace std::complex_literals;

auto z = 1i; // std::complex<double>
```

Literały `"s"` nie kolidują ze sobą, ponieważ:

* `"tekst"s` działa tylko dla **literałów napisowych**,
* `10s` działa tylko dla **liczb**, tworząc `std::chrono::seconds`.

Kolejne standardowe literały dodały późniejsze standardy:

* **C++17** — `"tekst"sv` tworzy `std::string_view` (`using namespace std::string_view_literals;`),
* **C++20** — w `<chrono>` dodano literały `d` (dni, `std::chrono::days`) i `y` (lata, `std::chrono::year`), np. `5d`, `2026y`.

***

#### Model pamięci dla wielowątkowości

C++11 standaryzuje wsparcie dla programowania wielowątkowego.

Składa się to z dwóch części:

* modelu pamięci, który pozwala na współistnienie wielu wątków w programie,
* wsparcia bibliotecznego dla interakcji między wątkami (zob. sekcję o mechanizmach wątkowych w artykule).

Model pamięci definiuje, kiedy wiele wątków może uzyskiwać dostęp do tego samego miejsca w pamięci oraz określa, kiedy zmiany dokonane przez jeden wątek stają się widoczne dla innych wątków.

##### Pamięć lokalna dla wątku (thread-local storage)

W środowisku wielowątkowym powszechne jest, że każdy wątek ma pewne unikalne zmienne. Dzieje się tak już dla zmiennych lokalnych funkcji, ale nie dotyczy to zmiennych globalnych i statycznych.

Nowy czas życia obiektu — **thread‑local** (oprócz istniejących: _static_, _dynamic_ i _automatic_) — jest oznaczany specyfikatorem przechowywania `thread_local`.

Każdy obiekt, który mógłby mieć statyczny czas życia (tj. żyć przez cały czas wykonywania programu), może zamiast tego mieć czas życia związany z wątkiem. Intencją jest to, że podobnie jak inne zmienne o czasie życia statycznego, obiekt thread‑local może być inicjalizowany konstruktorem i niszczony destruktorem.

```cpp
thread_local int licznikWatku = 0; // każdy wątek ma własną, niezależną kopię tej zmiennej

void pracuj()
{
    ++licznikWatku; // zmienia kopię bieżącego wątku — nie ma wyścigu danych z innymi wątkami
}
```

***

##### Jawnie domyślne funkcje specjalne (explicitly defaulted special member functions)

W C++03 kompilator dostarcza dla klas, które ich nie definiują samodzielnie:

* konstruktor domyślny,
* konstruktor kopiujący,
* operator przypisania kopiującego (`operator=`),
* destruktor.

Programista może nadpisać te domyślne implementacje, definiując własne wersje. C++ definiuje także kilka globalnych operatorów (np. `operator new`), które działają dla wszystkich klas i które programista może nadpisać.

Jednak kontrola nad tworzeniem tych domyślnych funkcji była ograniczona. Uczynienie klasy niekopiowalną często osiągano przez zadeklarowanie prywatnego konstruktora kopiującego i operatora przypisania **bez ich definicji**. Próba użycia takich funkcji narusza Zasadę jednej definicji (One Definition Rule, ODR). Choć diagnostyka nie jest wymagana, naruszenia mogą skutkować błędem linkera.

W przypadku konstruktora domyślnego kompilator **nie wygeneruje go**, jeśli klasa ma zdefiniowany **jakikolwiek inny konstruktor**.

C++11 pozwala na:

* **jawne zadeklarowanie użycia domyślnych** funkcji specjalnych (`= default`),
* **jawne usunięcie** funkcji (`= delete`).

Przykład:

```cpp
class JakisTyp
{
    JakisTyp() = default; // Konstruktor domyślny jest jawnie zadeklarowany.
    JakisTyp(InnyTyp wartosc);
};
```

***

##### Jawnie usunięte funkcje (explicitly deleted functions)

Funkcję można jawnie wyłączyć. Jest to przydatne do zapobiegania niejawnym konwersjom typów.

Specyfikator `= delete` może być użyty, aby zabronić wywołań funkcji z określonymi typami parametrów:

```cpp
void noInt(double i);
void noInt(int) = delete;
```

Próba wywołania `noInt()` z argumentem typu `int` zostanie odrzucona przez kompilator, zamiast wykonywać cichą konwersję do `double`. Wywołanie `noInt()` z `float` nadal działa.

Możliwe jest zabronienie wywołań funkcji dla dowolnego typu innego niż `double` przy użyciu szablonu:

```cpp
double onlyDouble(double d)
{
    return d;
}

template <typename T>
double onlyDouble(T) = delete;
```

Wywołanie `onlyDouble(1.0)` zadziała, natomiast `onlyDouble(1.0f)` spowoduje błąd kompilacji.

Funkcje składowe klas i konstruktory również można usuwać. Na przykład można zapobiec kopiowaniu obiektów klasy przez usunięcie konstruktora kopiującego i operatora przypisania:

```cpp
class NieKopiowalny
{
public:
    NieKopiowalny();
    NieKopiowalny(const NieKopiowalny&) = delete;
    NieKopiowalny& operator=(const NieKopiowalny&) = delete;
};
```

###### Uzupełnienie (C++26): uzasadnienie przy `= delete`

Komunikat błędu po wywołaniu usuniętej funkcji (np. „use of deleted function”) mówi tylko, **że** funkcja jest usunięta, a nie **dlaczego**. C++26 pozwala dopisać uzasadnienie w postaci literału napisowego, które kompilator wypisze w komunikacie:

```cpp
void foo(int)
{
}

void foo(double) = delete("użyj foo(int); double powodowałby utratę precyzji");   // powód trafi do komunikatu błędu

// foo(1.5);   // błąd kompilacji, a w komunikacie: "... użyj foo(int); double powodowałby utratę precyzji"
```

Napis musi być zwykłym literałem napisowym (bez składania w czasie kompilacji).

***

#### Typ `long long int`

W C++03 największym typem całkowitym był `long int`. Gwarantowano, że ma co najmniej tyle użytecznych bitów, co `int`. W praktyce powodowało to, że `long int` miał rozmiar **64 bity** w niektórych popularnych implementacjach, a **32 bity** w innych.

C++11 dodaje nowy typ całkowity: **`long long int`**, aby rozwiązać ten problem.

Gwarantuje się, że:

* jest co najmniej tak duży jak `long int`,
* ma **nie mniej niż 64 bity**.

Typ ten został pierwotnie wprowadzony w standardzie **C99**, a większość kompilatorów C++ już wcześniej wspierała go jako rozszerzenie.

##### Uzupełnienie (C++20): gwarantowana reprezentacja two's complement

C++20 gwarantuje, że wszystkie typy całkowite ze znakiem używają reprezentacji **uzupełnienia do dwóch** (ang. _two's complement_). Przed C++20 standard dopuszczał inne reprezentacje (uzupełnienie do jedności, znak-moduł), choć w praktyce wszystkie liczące się platformy używały two's complement.

Oznacza to, że:

* konwersje między typami całkowitymi ze znakiem i bez znaku są teraz w pełni zdefiniowane i przewidywalne,
* operacje bitowe na liczbach ze znakiem mają dokładnie zdefiniowane wyniki.

> **Uwaga:** przepełnienie liczb całkowitych ze znakiem (`signed integer overflow`) nadal jest **niezdefiniowanym zachowaniem** — gwarancja two's complement nie zmienia tego faktu.

***

#### (C++14): literały binarne (`0b`, `0B`)

C++14 wprowadza możliwość zapisu wartości liczbowych w postaci binarnej. Nowa składnia wykorzystuje przedrostki:

* `0b`
* `0B`

Przykłady:

```cpp
int mask = 0b101010;     // 42
int flags = 0B1100'0011; // 195 (można łączyć z apostrofami)
```

Literały binarne są szczególnie przydatne przy:

* operacjach bitowych,
* programowaniu niskopoziomowym,
* definiowaniu masek i flag,
* pracy z rejestrami sprzętowymi.

Składnia ta jest zgodna z wieloma innymi językami (Java, C#, Swift, Go, Scala, Python, Ruby, OCaml) i była dostępna jako rozszerzenie w niektórych kompilatorach C już od 2007 roku.

***

#### (C++14): separatory cyfr w literałach liczbowych

C++14 pozwala używać apostrofu (`'`) jako **separatora cyfr** w literałach liczbowych. Separator może być stosowany **dowolnie**, zarówno w literałach całkowitych, jak i zmiennoprzecinkowych, a także w literałach binarnych.

Przykłady:

```cpp
auto literal_calkowity          = 1'000'000;
auto literal_zmiennoprzecinkowy = 0.000'015'3;
auto literal_binarny            = 0b0100'1100'0110;
auto styl_indyjski             = 12'00'00'000; // grupowanie w stylu indyjskim: 12 crore = 120 000 000
```

Separatory cyfr:

* nie wpływają na wartość liczbową,
* służą wyłącznie poprawie czytelności,
* mogą być stosowane w dowolnych miejscach **między dwiema cyframi** — nie mogą stać na początku ani na końcu liczby, bezpośrednio po przedrostku (`0x'FF` i `0b'1` to błąd) ani obok kropki dziesiętnej,
* są zgodne z podobnymi mechanizmami w innych językach (Java, C#, Swift, Python).

Mechanizm ten ułatwia szybkie rozpoznawanie dużych liczb przez człowieka (tzw. _subitizing_), szczególnie w kodzie niskopoziomowym, obliczeniach finansowych i pracy z dużymi stałymi.

***

#### (C++23): sufiksy `z` i `uz` dla literałów całkowitych

Zapis `auto i = 0;` daje `int`, a `v.size()` zwraca `std::size_t` (bez znaku), co powodowało ostrzeżenia o porównaniu liczb ze znakiem i bez znaku. C++23 dodaje sufiksy:

* `uz` / `UZ` — literał typu `std::size_t`,
* `z` / `Z` — literał typu ze znakiem odpowiadającego `std::size_t` (`std::make_signed_t<std::size_t>`).

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3 };

    for (auto i = 0uz; i < v.size(); ++i)   // i ma typ std::size_t — brak ostrzeżenia
    {
        std::cout << v[i] << "\n";
    }

    auto roznica = 5z - 8z;   // wynik -3 (typ ze znakiem)
}
```

Sufiksy można łączyć w dowolnej kolejności (`uz`, `zu`, `UZ`, `ZU`).

***

#### (C++23): rozszerzone typy zmiennoprzecinkowe (`<stdfloat>`)

Nagłówek `<stdfloat>` definiuje typy zmiennoprzecinkowe o **ściśle określonej** szerokości (zgodne z IEEE 754 oraz formatem `bfloat16` stosowanym w uczeniu maszynowym):

| Typ               | Rozmiar                       | Sufiks literału |
| ----------------- | ----------------------------- | --------------- |
| `std::float16_t`  | 16 bitów                      | `f16`           |
| `std::float32_t`  | 32 bity                       | `f32`           |
| `std::float64_t`  | 64 bity                       | `f64`           |
| `std::float128_t` | 128 bitów                     | `f128`          |
| `std::bfloat16_t` | 16 bitów (inny rozkład bitów) | `bf16`          |

```cpp
#include <stdfloat>

std::float32_t a = 1.5f32;
std::float64_t b = 2.5f64;
```

Wszystkie te typy są **opcjonalne** — implementacja może ich nie dostarczać. Dostępność można sprawdzić makrami `__STDCPP_FLOAT16_T__`, `__STDCPP_FLOAT32_T__`, `__STDCPP_FLOAT64_T__`, `__STDCPP_FLOAT128_T__` i `__STDCPP_BFLOAT16_T__`. Typ `std::float32_t` nie musi być tym samym typem co `float` (choć często jest tak reprezentowany).

***

#### Asercje statyczne (static assertions)

W C++03 istniały dwie metody testowania asercji:

* makro `assert` — sprawdzane **w czasie wykonywania**,
* dyrektywa preprocesora `#error` — sprawdzana **podczas preprocessingu**, czyli **przed** instancjacją szablonów.

Żadna z nich nie nadaje się do testowania własności zależnych od parametrów szablonu.

C++11 wprowadza nowe narzędzie: **asercje statyczne**, testowane **w czasie kompilacji**, za pomocą słowa kluczowego `static_assert`.

Deklaracja ma postać:

```cpp
static_assert(wyrazenie_stale, komunikat_bledu);
```

Przykłady:

```cpp
static_assert((GREEKPI > 3.14) && (GREEKPI < 3.15),
              "Wartość GREEKPI jest niedokładna!");
```

```cpp
template <class Typ>
struct Sprawdz
{
    static_assert(sizeof(int) <= sizeof(Typ),
                  "Typ jest zbyt mały!");
};
```

```cpp
using std::is_integral;

template <class Liczbowy>
Liczbowy foo(Liczbowy x, Liczbowy y)
{
    static_assert(is_integral<Liczbowy>::value,
                  "Parametr foo() musi być typem całkowitoliczbowym.");

    return x + y;
}
```

Jeśli wyrażenie stałe jest `false`, kompilator generuje komunikat o błędzie.

Pierwszy przykład jest podobny do `#error`, ale preprocesor obsługuje tylko typy całkowite. W drugim przykładzie asercja jest sprawdzana **przy każdej instancjacji** szablonu `Sprawdz`.

Asercje statyczne są użyteczne także poza szablonami. Na przykład implementacja algorytmu może zakładać, że `long long` jest większy niż `int` — założenie prawdziwe na większości systemów, ale **niegwarantowane** przez standard. `static_assert` pozwala wykryć takie niezgodności **w czasie kompilacji**.

**Po co używać `static_assert`?**

* **Wcześniejsze wykrywanie błędów** — błąd zgłasza kompilator, a nie dopiero działający program (albo, co gorsza, użytkownik). Zwykłe `assert` sprawdza warunek dopiero w czasie działania programu.
* **Jawny zapis założeń** — rozmiar typu, wyrównanie, układ struktury (np. gdy dane są zapisywane do pliku lub wysyłane przez sieć) stają się częścią kodu, a nie niewidoczną wiedzą autora.
* **Czytelne komunikaty w szablonach** — zamiast kilkudziesięciu linii błędów z wnętrza szablonu użytkownik dostaje jedno zdanie, np. „Parametr foo() musi być typem całkowitoliczbowym”.
* **Brak kosztu w czasie działania** — asercja nie generuje żadnego kodu.

`static_assert` jest deklaracją, więc można go użyć w zakresie przestrzeni nazw, wewnątrz klasy i wewnątrz funkcji. Warunek musi być wyrażeniem stałym; zwykle łączy się go z `sizeof`, `alignof` i cechami typów z `<type_traits>`:

```cpp
// Zakładamy, że struktura ma dokładnie 8 bajtów (np. bo zapisujemy ją do pliku binarnego).
struct Naglowek
{
    std::uint32_t identyfikator;
    std::uint32_t rozmiar;
};

static_assert(sizeof(Naglowek) == 8, "Naglowek musi mieć dokładnie 8 bajtów!");
```

##### Uzupełnienie (C++17): komunikat błędu jest opcjonalny

Od C++17 komunikat błędu w `static_assert` stał się **opcjonalny**:

```cpp
static_assert(sizeof(int) == 4);
```

Jeśli warunek jest fałszywy, kompilator generuje domyślny komunikat.

***

##### Uzupełnienie (C++23): `static_assert(false)` w szablonach i konwersje do `bool`

**`static_assert(false)` w szablonach.** Do C++20 wpisanie `static_assert(false, "...")` w gałęzi szablonu powodowało błąd kompilacji **nawet bez instancjacji**, bo warunek nie zależał od parametru szablonu. Trzeba było stosować sztuczkę z pomocniczą zmienną zależną od `T`:

```cpp
template <typename T>
inline constexpr bool zawszeFalsz = false;   // obejście w C++20
```

C++23 (wprowadzone jako poprawka także dla C++20) rozwiązuje ten problem — poniższy kod jest poprawny:

```cpp
template <typename T>
void obsluz(const T& wartosc)
{
    if constexpr (std::is_integral_v<T>)
    {
        // obsługa liczb całkowitych
    }
    else
    {
        static_assert(false, "Nieobsługiwany typ");   // błąd tylko przy instancjacji dla złego typu
    }
}
```

**Konwersje do `bool` w `static_assert` i `if constexpr`.** Warunek jest teraz dopuszczony z konwersją zawężającą do `bool`:

```cpp
constexpr int flagi = 4;
static_assert(flagi, "flagi muszą być niezerowe");   // C++23: poprawne
                                                      // C++20: błąd (zawężająca konwersja int -> bool)
```

Pozwala to pisać `if constexpr (maska & flaga)` bez dodatkowego porównania `!= 0`.

##### Uzupełnienie (C++26): komunikat obliczany w czasie kompilacji

Do C++23 komunikatem w `static_assert` mógł być tylko literał napisowy. C++26 dopuszcza **dowolny obiekt**, który ma funkcje `size()` i `data()` (zwracające długość i wskaźnik do znaków) i są `constexpr` — więc komunikat można zbudować podczas kompilacji, np. dołączając do niego wartości z obliczeń:

```cpp
struct Komunikat
{
    constexpr std::size_t size() const { return 14; }
    constexpr const char* data() const { return "zly rozmiar!!!"; }
};

static_assert(sizeof(int) == 4, Komunikat{});   // warunek spełniony; gdyby nie był, komunikat pochodziłby z obiektu
```

W praktyce zamiast własnej klasy używa się `std::string_view` lub wyniku `std::format` w `constexpr`. Pozwala to np. wypisać w komunikacie faktyczny rozmiar typu zamiast ogólnego „zły rozmiar”.

***

#### Pozwolenie na użycie `sizeof` dla składowych klas bez jawnego obiektu

W C++03 operator `sizeof` można stosować do typów i obiektów, ale nie można było zrobić tego:

```cpp
struct JakisTyp
{
    InnyTyp skladowa;
};

sizeof(JakisTyp::skladowa); // Nie działa w C++03. Działa w C++11.
```

To wyrażenie powinno zwrócić rozmiar typu `InnyTyp`. W C++03 takie użycie jest zabronione i powoduje błąd kompilacji. C++11 pozwala na to.

Dotyczy to wyłącznie `sizeof`. Operandem `alignof` może być tylko **nazwa typu** (np. `alignof(InnyTyp)`), a nie składowa klasy.

> **Uwaga praktyczna:** To ułatwia pisanie metaprogramów i szablonów, gdzie chcemy odwołać się do właściwości typu składowej bez potrzeby tworzenia instancji obiektu.

***

#### Kontrola i odpytywanie wyrównania obiektów (Control and query object alignment)

C++11 pozwala odpytywać i kontrolować wyrównanie zmiennych za pomocą operatorów `alignof` i specyfikatora `alignas`.

**`alignof(T)`**:

* zwraca wymagane wyrównanie typu `T` (w bajtach, potęga dwójki),
* zwraca `std::size_t`,
* dla referencji zwraca wyrównanie typu, na który referencja wskazuje,
* dla tablic zwraca wyrównanie typu elementu tablicy.

**`alignas`**:

* kontroluje wyrównanie pamięci dla zmiennej,
* przyjmuje stałą lub typ,
* zapis `alignas(T)` jest równoważny `alignas(alignof(T))`.

Przykład:

```cpp
alignas(float) unsigned char bufor[sizeof(float)];
```

> **Wyjaśnienie dla początkujących:** Wyrównanie (alignment) oznacza, że adresy pamięci, pod którymi przechowywane są obiekty danego typu, muszą być wielokrotnością pewnej liczby bajtów. Nieprawidłowe wyrównanie może prowadzić do błędów sprzętowych lub spadku wydajności.

##### Uzupełnienie (C++17): interference sizes

Gdy dwa wątki zapisują do **różnych** zmiennych leżących w tej samej _linii pamięci podręcznej_ procesora (zwykle 64 bajty), sprzęt musi nieustannie synchronizować tę linię między rdzeniami, co mocno spowalnia program. Zjawisko to nazywa się _false sharing_ (fałszywe współdzielenie).

C++17 dodaje w nagłówku `<new>` dwie stałe:

* `std::hardware_destructive_interference_size` — minimalne odsunięcie dwóch obiektów, żeby **nie** trafiły do tej samej linii (dane modyfikowane przez różne wątki),
* `std::hardware_constructive_interference_size` — maksymalny rozmiar ciągłego obszaru, który **powinien** zmieścić się w jednej linii (dane używane razem).

```cpp
#include <atomic>
#include <new>

// Każdy licznik leży w osobnej linii pamięci podręcznej —
// dwa wątki zwiększające różne liczniki nie przeszkadzają sobie nawzajem.
struct Liczniki
{
    alignas(std::hardware_destructive_interference_size) std::atomic<int> licznikA{0};
    alignas(std::hardware_destructive_interference_size) std::atomic<int> licznikB{0};
};
```

***

##### Uzupełnienie (C++23): `std::aligned_storage` i `std::aligned_union` są przestarzałe

Cechy `std::aligned_storage` i `std::aligned_union` służyły do tworzenia surowego bufora o określonym rozmiarze i wyrównaniu. C++23 oznacza je jako **przestarzałe** — ich zastępstwem jest zwykła tablica `std::byte` z `alignas`:

```cpp
// Stary sposób (przestarzały w C++23)
std::aligned_storage_t<sizeof(T), alignof(T)> staryBufor;

// Nowy sposób
alignas(T) std::byte nowyBufor[sizeof(T)];
```

Dla `std::aligned_union` odpowiednikiem jest bufor `std::byte` o rozmiarze największego z typów oraz `alignas` dla każdego z nich. Powód zmiany: stare cechy miały znane wady (m.in. niewygodny interfejs oparty na `::type` i problemy z gwarancją wyrównania), a nowy zapis jest prostszy i czytelniejszy.

***

#### Pozwolenie na implementacje z automatycznym zbieraniem śmieci (Allow garbage collected implementations)

W poprzednich standardach C++ przewidziano mechanizmy sterowane przez programistę (np. `set_new_handler`), ale **nie zdefiniowano pojęcia osiągalności obiektów** w kontekście automatycznego zbierania śmieci.

C++11 definiuje warunki, kiedy wartości wskaźnikowe są **„bezpiecznie pochodne”** od innych wartości.

Implementacja może zadeklarować, że działa w trybie **strict pointer safety**. W takim przypadku wskaźniki, które nie są pochodne zgodnie z tymi regułami, mogą stać się nieprawidłowe.

> **Nota:** Standard **nie wymusza** implementacji garbage collectora, ale pozwala implementacjom, które go oferują, działać w sposób zgodny ze standardem.

##### Uzupełnienie (C++23): usunięcie wsparcia dla garbage collectora

C++23 **usuwa** z języka opisane wyżej mechanizmy przygotowane pod garbage collector, ponieważ żadna znacząca implementacja ich nigdy nie wykorzystała. Usunięto m.in.:

* pojęcie _strict pointer safety_ (wskaźników „bezpiecznie pochodnych”),
* funkcje `std::declare_reachable`, `std::undeclare_reachable`, `std::declare_no_pointers`, `std::undeclare_no_pointers`,
* funkcję `std::get_pointer_safety` oraz typ `std::pointer_safety`.

Program, który tych elementów nie używał (a tak jest w przytłaczającej większości przypadków), nie wymaga żadnych zmian. Zarządzanie pamięcią pozostaje zadaniem programisty i inteligentnych wskaźników.

#### (C++26): Niezainicjowane zmienne — zachowanie błędne (erroneous behavior)

W C++ zmienna lokalna typu `int` bez inicjalizatora ma **nieokreśloną wartość**, a jej odczyt do C++23 był **niezdefiniowanym zachowaniem** (ang. _undefined behavior_ — UB), czyli „wszystko może się zdarzyć”, łącznie z optymalizacją, która usunie fragment kodu:

```cpp
int licznik;                 // brak inicjalizatora
std::cout << licznik << "\n"; // C++23: UB; C++26: zachowanie błędne
```

UB jest groźne, bo kompilator może założyć, że odczyt się nie zdarzy, i na tej podstawie zmienić resztę programu. Wielu programistów nieświadomie zostawiało takie zmienne, a część podatności bezpieczeństwa wynika właśnie z odczytu niezainicjowanej pamięci.

C++26 wprowadza nową kategorię: **zachowanie błędne** (ang. _erroneous behavior_). Odczyt niezainicjowanej zmiennej jest nadal **błędem w kodzie**, ale nie jest UB — zmienna dostaje **określoną przez implementację, „błędną” wartość**, a kompilator zaleca się, by to zasygnalizował (ostrzeżenie, przerwanie programu w trybie diagnostycznym, `-fsanitize`). Skutki są więc przewidywalne i ograniczone:

* program nie może „zrobić czegokolwiek” — wartość jest ustalona (ale zależy od implementacji i nie należy na niej polegać),
* kompilator nie może zakładać, że odczyt się nie zdarzy, więc nie usunie kodu na tej podstawie,
* dobre kompilatory nadal mogą wykryć błąd i ostrzec lub zatrzymać program (to zachowanie, nie wyjątek).

Zmiana nie wymaga poprawek w kodzie i podnosi bezpieczeństwo. Wyjątek dla sytuacji, w których inicjalizacja jest zbyt kosztowna (np. ogromny bufor, który za chwilę zostanie wypełniony), opisuje atrybut `[[indeterminate]]` (patrz sekcja „Atrybuty”).

> **Uwaga:** w C++26 nadal dobrą praktyką jest inicjalizowanie zmiennych (`int licznik = 0;` lub `int licznik{};`) — zachowanie błędne to siatka bezpieczeństwa, a nie zalecany styl. Zmiana dotyczy zmiennych automatycznych; kompilatory od lat oferują podobne opcje (np. `-ftrivial-auto-var-init`).

***

#### (C++26): `#embed` — wczytywanie plików do programu

Program często potrzebuje dołączyć dane binarne: ikonę, czcionkę, tabelę, certyfikat. W C++03–C++23 sposobów było kilka i żaden nie był dobry: program `xxd -i` zamieniał plik w tablicę liczb i ręcznie wstawiał ją do kodu, można było też użyć asemblera (`.incbin`) lub wielkich literałów napisowych. Wszystko to zależało od narzędzi spoza języka i było bardzo wolne dla dużych plików.

C++26 (i C23) wprowadzają dyrektywę preprocesora **`#embed`**, która wstawia zawartość pliku jako listę liczb rozdzielonych przecinkami:

```cpp
// Plik "dane.bin" zawiera trzy bajty: 'a', 'b', 'c'
const unsigned char dane[] =
{
    #embed "dane.bin"          // preprocesor zamienia to na: 97, 98, 99
};

static_assert(sizeof(dane) == 3);   // tablica ma tyle elementów, ile bajtów miał plik
```

Dyrektywa przyjmuje parametry, m.in. `limit(n)` (wczytaj tylko `n` pierwszych bajtów), `prefix(…)`, `suffix(…)` oraz `if_empty(…)`. Do sprawdzania, czy dyrektywa jest dostępna i czy plik istnieje, służy wyrażenie `__has_embed`:

```cpp
#if __has_embed("dane.bin") == __STDC_EMBED_FOUND__
    constexpr bool plik_istnieje = true;
#else
    constexpr bool plik_istnieje = false;
#endif
```

Zaletą jest szybkość (kompilator wczytuje plik bez budowania miliona tokenów) i brak zewnętrznych narzędzi.

> **Dostępność:** Clang od wersji 19, GCC od wersji 15.

***

#### Atrybuty (Attributes)

C++11 wprowadza ujednoliconą składnię dla rozszerzeń kompilatora i narzędzi w postaci **atrybutów**, zapisywanych w podwójnych nawiasach kwadratowych `[[...]]`. Wcześniej rozszerzenia te były realizowane za pomocą dyrektywy `#pragma` lub vendor‑specyficznych słów kluczowych (np. `__attribute__` w GCC, `__declspec` w MSVC).

Atrybut można stosować do różnych elementów kodu źródłowego. Przykład:

```cpp
int [[atrybut1]] zmienna [[atrybut2, atrybut3]];

[[atrybut4(arg1, arg2)]] if (warunek)
{
    [[dostawca::atrybut5]] return zmienna;
}
```

W powyższym przykładzie:

* `atrybut1` odnosi się do **typu** zmiennej `zmienna`,
* `atrybut2` i `atrybut3` odnoszą się do **samej zmiennej**,
* `atrybut4` odnosi się do **instrukcji `if`**,
* `dostawca::atrybut5` odnosi się do **instrukcji `return`**.

Ogólne zasady (z pewnymi wyjątkami):

* atrybut dla **nazwanego bytu** umieszcza się **po nazwie**,
* atrybut dla **nienazwanego bytu** umieszcza się **przed** tym bytem,
* w jednej parze `[[...]]` można wymienić **wiele atrybutów**,
* atrybuty mogą przyjmować **argumenty**,
* atrybuty mogą być zdefiniowane w **przestrzeniach nazw dostawców** (np. `vendor::attr`).

Zalecenie: atrybuty **nie powinny zmieniać semantyki programu** — kod powinien zachowywać ten sam sens nawet wtedy, gdy atrybuty zostaną zignorowane. Atrybuty służą głównie do przekazywania kompilatorowi dodatkowych informacji (diagnostyka, optymalizacje, analiza kodu). Nie jest to reguła bez wyjątków: np. `[[noreturn]]` i `[[assume]]` wpływają na generowany kod, a `[[no_unique_address]]` może zmienić układ obiektu w pamięci.

C++11 definiuje dwa standardowe atrybuty:

* `[[noreturn]]` — informuje, że funkcja **nie zwraca** (np. funkcja kończąca program):

```cpp
[[noreturn]] void zakoncz(const char* komunikat)
{
    std::cerr << komunikat << "\n";
    std::exit(1);   // funkcja nigdy nie wraca do miejsca wywołania
}
```

Dzięki temu kompilator wie, że kod po wywołaniu `zakoncz(...)` jest nieosiągalny, i nie ostrzega np. o braku instrukcji `return` w dalszej części funkcji,

* `[[carries_dependency]]` — pomaga optymalizować kod wielowątkowy, wskazując, że argumenty funkcji lub wartość zwracana **niosą zależność pamięciową**. Atrybut był związany z kolejnością pamięci `std::memory_order_consume`, której nie udało się zaimplementować tak, jak opisywał ją standard (kompilatory i tak traktują ją jak `memory_order_acquire`). **W C++26 atrybut został usunięty** (P3475), a `memory_order_consume` i `std::kill_dependency` oznaczono jako przestarzałe — w nowym kodzie należy używać `memory_order_acquire`.

> **Ostrzeżenie:** chociaż atrybuty są bezpiecznym mechanizmem rozszerzeń, używanie vendor‑specyficznych atrybutów może zmniejszyć przenośność kodu. Zawsze sprawdź, czy atrybut ma znaczenie w docelowych kompilatorach.

##### Rozszerzalność atrybutów

Standard C++ dopuszcza dodawanie nowych atrybutów w przyszłych wersjach języka. Już dziś niektóre kompilatory mają własne rozszerzenia, które:

* podpowiadają optymalizacje,
* dodają metadane dla debuggera lub linkera,
* wprowadzają atrybuty bezpieczeństwa,
* wspierają _reflection_ (programowanie refleksyjne),
* dodają informacje potrzebne do współpracy z innymi językami.

Takie rozszerzenia mogą przyjmować parametry w nawiasach, np.:

```cpp
[[gnu::hot]]
[[clang::annotate("info")]]
```

Rozszerzenia specyficzne dla kompilatora powinny mieć własną przestrzeń nazw atrybutu (np. `gnu::`, `clang::`); w starszych, niestandardowych słowach kluczowych stosuje się prefiks `__` (np. `__attribute__`).

***

##### (C++14): atrybut `[[deprecated]]`

C++14 wprowadza atrybut:

```cpp
[[deprecated("Powód oznaczenia jako przestarzałe")]]
```

Służy do oznaczania elementów programu jako **przestarzałych**, co powoduje generowanie ostrzeżeń kompilatora przy ich użyciu. Można podać opcjonalny komunikat wyjaśniający powód wycofania i sugerujący alternatywę.

Atrybut `[[deprecated]]` może być stosowany do:

* funkcji,
* metod klas,
* zmiennych,
* pól klas,
* typów (klas, `typedef`, wyliczeń),
* specjalizacji szablonów,
* przestrzeni nazw i elementów wyliczenia — składnia atrybutów w tych miejscach jest dozwolona od C++17 (patrz niżej).

Przykład:

```cpp
[[deprecated]]
int funkcja_f();

[[deprecated("funkcja_g() nie jest bezpieczna wątkowo. Użyj funkcja_h()")]]
void funkcja_g(int& x);

void funkcja_h(int& x);

void test()
{
    int a = funkcja_f(); // ostrzeżenie: 'funkcja_f' jest przestarzała
    funkcja_g(a);        // ostrzeżenie: 'funkcja_g' jest przestarzała: funkcja_g() nie jest bezpieczna wątkowo. Użyj funkcja_h()
}
```

Atrybut ten pozwala stopniowo wycofywać stare API, jednocześnie zachowując kompatybilność wsteczną.

C++17 rozszerza też **miejsca**, w których można stosować atrybuty — od tej wersji wolno umieszczać je przy **przestrzeniach nazw** oraz **elementach wyliczenia**:

```cpp
namespace [[deprecated]] stareApi
{
    void funkcja();
}

enum class Kolor
{
    Czerwony,
    Zielony [[deprecated]],  // konkretny element wyliczenia (ang. enumerator) oznaczony jako przestarzały
    Niebieski
};
```

Przed C++17 atrybuty przy przestrzeniach nazw i elementach wyliczenia były niedozwolone lub zależne od kompilatora.

***

##### (C++17): atrybuty `[[fallthrough]]`, `[[nodiscard]]`, `[[maybe_unused]]`

C++17 dodaje trzy standardowe atrybuty, które pomagają kompilatorowi wykrywać błędy i jednocześnie unikać zbędnych ostrzeżeń.

###### `[[nodiscard]]` — wartość zwracana nie powinna być ignorowana

Wiele błędów bierze się stąd, że programista wywołuje funkcję i nie sprawdza jej wyniku (np. kodu błędu) albo zakłada, że funkcja coś zmienia, choć ona tylko zwraca wartość. Atrybut `[[nodiscard]]` sprawia, że kompilator ostrzega, gdy wynik zostanie zignorowany:

```cpp
[[nodiscard]] int policz();   // wynik trzeba wykorzystać

void test()
{
    policz();            // ostrzeżenie: zignorowano wartość zwróconą przez funkcję oznaczoną [[nodiscard]]
    int n = policz();    // poprawnie — wynik został użyty
    (void)policz();      // jawne zignorowanie wyniku — to wycisza ostrzeżenie
}
```

Atrybut można też przypisać do **typu** — wtedy ostrzeżenie dotyczy każdej funkcji, która zwraca ten typ przez wartość:

```cpp
struct [[nodiscard]] KodBledu
{
    int kod;
};

KodBledu otworzPlik();   // wywołanie bez użycia wyniku da ostrzeżenie
```

###### Uzupełnienie (C++20): `[[nodiscard]]` z uzasadnieniem i przy konstruktorach

C++20 pozwala dodać do atrybutu **tekst wyjaśniający**, który kompilator wyświetli w ostrzeżeniu, oraz oznaczać nim konstruktory (ostrzeżenie, gdy utworzony obiekt jest od razu odrzucany):

```cpp
[[nodiscard("Wynik zawiera kod błędu, którego nie wolno ignorować")]]
int zapisz(const char* sciezka);
```

Od C++20 wiele funkcji biblioteki standardowej jest oznaczonych `[[nodiscard]]` (np. `std::vector::empty()`, które tylko sprawdza stan — a łatwo je pomylić z `clear()`).

###### `[[maybe_unused]]` — element może nie być używany

Kompilatory ostrzegają o nieużywanych parametrach i zmiennych. Czasem jednak brak użycia jest zamierzony — np. zmienna jest używana tylko w `assert`, który w wersji release znika z kodu:

```cpp
void przetworz([[maybe_unused]] int zarezerwowane, int liczba)   // parametr celowo nieużywany
{
    [[maybe_unused]] int kontrola = liczba * 2;   // używana tylko w assert
    assert(kontrola > 0);                         // przy NDEBUG assert jest usuwany — bez atrybutu byłoby ostrzeżenie
}
```

Atrybut można stosować do zmiennych, parametrów, funkcji, typów, pól, elementów wyliczenia oraz nazw w wiązaniach strukturalnych.

###### `[[fallthrough]]` — zamierzone przejście do następnego `case`

Klasyczny błąd w `switch` to **zapomniany `break`** — wykonanie „przepada” do następnej etykiety. Kompilatory potrafią o tym ostrzegać (np. `-Wimplicit-fallthrough`), ale ostrzeżenie byłoby uciążliwe, gdy przejście jest celowe. Atrybut `[[fallthrough]];` jawnie pokazuje, że tak ma być:

```cpp
switch (poziom)
{
    case 3:
        wlaczAlarm();
        [[fallthrough]];   // zamierzone: wykonaj też kod z "case 2"
    case 2:
        zapiszLog();
        break;
    default:
        break;
}
```

Atrybut zapisuje się jako osobną instrukcję (ze średnikiem) tuż przed następną etykietą.

###### Uzupełnienie (C++17): `using` w atrybutach i nieznane atrybuty

* Zapis `[[using gnu: hot, always_inline]]` oznacza to samo co `[[gnu::hot, gnu::always_inline]]` — nie trzeba powtarzać nazwy przestrzeni nazw atrybutu.
* Atrybut, którego kompilator nie zna, jest **ignorowany** (kompilator może najwyżej wypisać ostrzeżenie). Dzięki temu kod z atrybutami jednego kompilatora kompiluje się w innym; w C++11 zachowanie w takim przypadku było zależne od implementacji.

***

##### (C++20): atrybuty `[[likely]]` i `[[unlikely]]`

Nowoczesne procesory „zgadują”, którą gałąź instrukcji warunkowej wykona program, i z wyprzedzeniem przygotowują kolejne instrukcje (tzw. _branch prediction_ — przewidywanie skoków). Dobre zgadnięcie przyspiesza program, a pomyłka kosztuje kilkanaście cykli procesora. C++20 pozwala podpowiedzieć kompilatorowi, która gałąź jest bardziej (lub mniej) prawdopodobna:

```cpp
if (liczbaElementow > 0) [[likely]]   // zwykle są dane do przetworzenia
{
    przetworz();
}
else [[unlikely]]                     // pusta lista to rzadki przypadek
{
    obsluzBrakDanych();
}
```

Atrybut zapisuje się **po warunku** (przed instrukcją danej gałęzi), a nie wewnątrz nawiasów. Można go też użyć przy etykiecie `case`:

```cpp
switch (kod)
{
    [[likely]] case 1:     // kod == 1 jest znacznie częstszy niż pozostałe
        obsluzTypowy();
        break;
    case 2:
        obsluzInny();
        break;
}
```

Zasady i uwagi:

* to tylko **podpowiedź** — kompilator może ją zignorować, a program zawsze działa poprawnie, nawet gdy podpowiedź jest błędna (zmienia się tylko szybkość),
* nie wolno oznaczyć obu przeciwstawnych gałęzi tak, by sprzeczne podpowiedzi dotyczyły tej samej ścieżki,
* używaj ich dopiero po zmierzeniu wydajności — w typowym kodzie nowoczesne procesory przewidują skoki dobrze i zysk bywa niewielki.

***

##### (C++20): atrybut `[[no_unique_address]]`

W C++ każdy obiekt musi mieć unikalny adres, nawet jeśli nie ma żadnych pól (pusta klasa zajmuje co najmniej 1 bajt). Powoduje to marnowanie pamięci przy przechowywaniu pustych obiektów pomocniczych (np. alokatorów, komparatorów).

`[[no_unique_address]]` pozwala kompilatorowi **nie rezerwować miejsca** dla pola jeśli jego typ jest pusty i nie potrzebuje unikalnego adresu:

```cpp
struct PustyAlokator {};

struct BezAtrybutu
{
    PustyAlokator alok; // zajmuje co najmniej 1 bajt + padding
    int dane;
};
// sizeof(BezAtrybutu) == 8 (typowo)

struct ZAtrybutem
{
    [[no_unique_address]] PustyAlokator alok; // może nie zajmować miejsca
    int dane;
};
// sizeof(ZAtrybutem) == 4 (typowo)
```

Dotychczas ten sam efekt uzyskiwano przez **dziedziczenie po pustej klasie** (optymalizacja pustej klasy bazowej, _EBO_), co było mniej czytelne i nie zawsze możliwe (np. dla klas `final`).

Uwagi:

* dwa pola **tego samego** pustego typu nadal muszą mieć różne adresy, więc jedno z nich zajmie miejsce,
* atrybut zmienia układ obiektu w pamięci, więc ma znaczenie dla zgodności binarnej (ABI),
* kompilator MSVC ignoruje standardowy `[[no_unique_address]]`; ma własny odpowiednik `[[msvc::no_unique_address]]`.

Używane wewnętrznie przez implementacje STL do optymalizacji kontenerów z niestandardowymi alokatorami i komparatorami.

***

##### (C++23): atrybut `[[assume]]`

C++23 wprowadza atrybut, który pozwala **obiecać kompilatorowi**, że w danym miejscu pewien warunek jest prawdziwy:

```cpp
void wyzeruj(float* dane, int n)
{
    [[assume(n > 0 && n % 8 == 0)]];   // obietnica: n jest dodatnie i podzielne przez 8

    for (int i = 0; i < n; ++i)
    {
        dane[i] = 0.0f;   // kompilator może pominąć obsługę „reszty” pętli i łatwiej ją zwektoryzować
    }
}
```

Atrybut zapisuje się jako osobną instrukcję: `[[assume(wyrażenie)]];`.

Ważne:

* **to nie jest asercja** — warunek **nie jest sprawdzany** w czasie działania programu i nie wolno na nim polegać jako na zabezpieczeniu,
* jeśli warunek w rzeczywistości jest fałszywy, zachowanie programu jest **niezdefiniowane**,
* wyrażenie z atrybutu **nie jest obliczane** w czasie działania programu, więc jego skutki uboczne (np. wywołanie funkcji zmieniającej stan) nigdy nie wystąpią — nie należy ich w nim umieszczać,
* używaj go tylko tam, gdzie warunek jest prawdziwy z całą pewnością, a pomiar wykazał, że optymalizacja jest potrzebna.

Wcześniej ten sam efekt dawały rozszerzenia kompilatorów: `__builtin_assume` (Clang), `__assume` (MSVC).

##### (C++23): `std::unreachable`

Choć `std::unreachable()` nie jest atrybutem, służy temu samemu celowi co `[[assume]]` — jest równoważna `[[assume(false)]]`. Funkcja z nagłówka `<utility>` oznacza miejsce, do którego **wykonanie nigdy nie powinno dojść**. Dojście do niej to niezdefiniowane zachowanie — ale dzięki temu kompilator może pominąć zbędne gałęzie:

```cpp
enum class Kierunek { Gora, Dol };

int znak(Kierunek k)
{
    switch (k)
    {
        case Kierunek::Gora: return 1;
        case Kierunek::Dol:  return -1;
        default:
            std::unreachable();   // wszystkie wartości wyliczenia są obsłużone wyżej
    }
}
```

Jest to standardowy odpowiednik `__builtin_unreachable()` (GCC/Clang) i `__assume(false)` (MSVC). Uwaga: jeśli do funkcji trafi wartość spoza wyliczenia (np. po błędnym rzutowaniu), program będzie miał niezdefiniowane zachowanie zamiast czytelnego błędu — w kodzie, któremu nie ufasz, lepiej obsłużyć taki przypadek jawnie.

##### Uzupełnienie (C++23): powtarzające się atrybuty

W C++20 ten sam atrybut nie mógł wystąpić dwukrotnie w jednej liście atrybutów. C++23 to dopuszcza:

```cpp
[[nodiscard, nodiscard]] int f();   // C++23: poprawne; C++20: błąd
```

Przydaje się głównie w kodzie generowanym przez makra, gdy ten sam atrybut może zostać dodany z dwóch miejsc.

##### (C++26): atrybut `[[indeterminate]]`

Atrybut `[[indeterminate]]` wyłącza zachowanie błędne opisane w sekcji o niezainicjowanych zmiennych: zmienna oznaczona nim **świadomie** pozostaje niezainicjowana, a jej odczyt przed zapisem jest — jak w C++23 — niezdefiniowanym zachowaniem. Służy do miejsc, w których koszt „bezpiecznej” inicjalizacji jest zbyt duży (np. wielki bufor, który zaraz zostanie w całości wypełniony przez funkcję systemową):

```cpp
void wczytaj(int deskryptor)
{
    [[indeterminate]] char bufor[65536];       // nie wypełniaj bufora "błędną" wartością — i tak zaraz go wypełnimy

    const auto n = odczytaj(deskryptor, bufor, sizeof(bufor));   // odczytaj — przykładowa funkcja zapisująca dane do bufora
    przetworz(bufor, n);
}
```

Atrybut stawia się przy deklaracji zmiennej lokalnej lub parametru funkcji. Zawsze trzeba mieć pewność, że wszystkie odczytywane elementy zostały wcześniej zapisane — kompilator nie będzie już pomagał.

***

#### (C++26): drobne zmiany w regułach języka

C++26 przynosi kilkanaście mniejszych poprawek. Poniżej te, które mogą zmienić zachowanie istniejącego programu lub są dobrze widoczne w kodzie.

##### Zwracanie referencji do obiektu tymczasowego jest błędem

Funkcja, która zwraca referencję związaną z obiektem tymczasowym, **do C++23 kompilowała się** (czasem z ostrzeżeniem), a po powrocie referencja wisiała (czytanie tej referencji to UB). C++26 uznaje taki kod za **błędny** (kompilator musi go odrzucić):

```cpp
const std::string& nazwa()
{
    return "ala";     // C++23: kompiluje się, zwraca referencję do tymczasowego std::string (UB przy użyciu)
                      // C++26: błąd kompilacji
}
```

Dotyczy to bezpośrednich przypadków — gdy typ zwracany to referencja, a zwracane wyrażenie tworzy obiekt tymczasowy.

##### Usuwanie wskaźnika do niekompletnego typu jest błędem

Wyrażenie `delete p`, gdzie `p` wskazuje typ znany tylko z deklaracji wstępnej (klasa niedokończona w tym miejscu), było niezdefiniowanym zachowaniem, jeśli pełna klasa miała nietrywialny destruktor (destruktor nie został wywołany). C++26 zmienia to na błąd kompilacji:

```cpp
class Zasob;                        // deklaracja wstępna; pełnej definicji nie widać w tym miejscu

void zwolnij(Zasob* p)
{
    delete p;                       // C++26: błąd kompilacji; wcześniej: UB lub ostrzeżenie
}
```

Dzięki temu błąd, który dawniej kończył się cichym wyciekiem lub uszkodzeniem pamięci, jest wykrywany od razu.

##### Pętle bez skutków ubocznych nie są już UB

Do C++23 kompilator mógł założyć, że każda pętla bez obserwowalnych skutków (bez wejścia/wyjścia, operacji atomowych i `volatile`) w końcu się skończy, więc nieskończoną pętlę tego rodzaju formalnie uznawano za niezdefiniowane zachowanie. Dotyczyło to także `while (true) {}` w programach wbudowanych, gdzie taka pętla bywa zamierzona (zatrzymanie po błędzie krytycznym). C++26 zawęża tę regułę: tzw. trywialne pętle nieskończone (ze stałym, prawdziwym warunkiem i pustym ciałem) **nie** są już niezdefiniowanym zachowaniem — kompilator ma je zachować.

##### Punkty kontrolne obserwowalnego zachowania: `std::observable()`

Funkcja `std::observable()` z `<utility>` ustanawia **punkt kontrolny**. Kompilator zachowuje wszystko, co program „pokazał światu” (zapisy do pliku, wypisania, operacje na `volatile`) **przed** punktem kontrolnym, nawet jeśli później w programie wystąpi UB. Dotąd UB mogło „cofnąć się w czasie” i usunąć również wcześniejsze wypisania. Mechanizm ten jest wykorzystywany w kontraktach (żeby wpisy w dzienniku zdążyły się zapisać, zanim program zostanie przerwany) i jest przydatny w kodzie diagnostycznym. Zwykłe programy nie muszą go wywoływać.

##### Mniejsze zmiany w napisach i preprocesorze

* **Napisy niewymagające obliczenia** (ang. _unevaluated strings_): literały napisowe w miejscach, w których nie są zamieniane na tablicę znaków (`static_assert`, `[[deprecated("…")]]`, `extern "C"`, `asm`), nie mogą mieć przedrostka kodowania (`u8`, `L` itd.) ani zawierać numerycznych sekwencji ucieczki (np. `\x41`, `\101`).
* **Znaki `@`, `$` i grawis (`` ` ``)** zostały dodane do podstawowego zestawu znaków źródłowych, co ujednolica C++ z C i upraszcza niektóre rozszerzenia.
* **Literał napisowy, którego nie da się zapisać w docelowym kodowaniu**, jest błędem (a nie ostrzeżeniem lub zamianą znaku na `?`).
* **Przetwarzanie preprocesorem i analiza leksykalna nie powodują już UB** — sytuacje, które dotąd formalnie dawały „niezdefiniowane zachowanie” (np. niektóre nieprawidłowe użycia `#` i `##` czy nietypowe sekwencje znaków), mają teraz określone zachowanie lub są po prostu błędem kompilacji.
* **Deklaracja modułu nie może powstać z makra** (`module` i `import` nie mogą być wynikiem rozwinięcia makra), co przyspiesza analizę zależności modułów.
* **Funkcja `main` może być w globalnym module** (nie musi być związana z żadnym nazwanym modułem).
* **Atrybuty standardowe są formalnie ignorowalne** — poprawny program zachowuje poprawność, jeśli kompilator zignoruje dowolny standardowy atrybut; norma uściśla, które z nich mogą wpływać na wygenerowany kod.
* **Listy w nawiasach klamrowych, tworzące tablice tymczasowe**, mogą mieć **pamięć statyczną** w sposób niewidoczny dla programisty (poprawa wydajności).

***

## Zmiany w standardowej bibliotece C++

W standardzie C++11 wprowadzono szereg nowych funkcji do standardowej biblioteki. Wiele z nich dałoby się zaimplementować w starym standardzie, ale część opiera się — w mniejszym lub większym stopniu — na nowych cechach rdzenia języka C++11.

Duża część nowych bibliotek została wcześniej zdefiniowana w dokumencie znanym jako **TR1 (Library Technical Report)**. Różne implementacje TR1 były dostępne w przestrzeni nazw `std::tr1`. W C++11 funkcje te przeniesiono do przestrzeni nazw `std`, a przy okazji niektóre z nich zostały zaktualizowane tak, by wykorzystywać nowe możliwości języka C++11 lub rozszerzone o funkcje, które były możliwe do zaimplementowania już w C++03, ale nie znalazły się w pierwotnym TR1.

### Ulepszenia istniejących komponentów biblioteki

C++11 wprowadza nowe cechy języka, z których mogą korzystać istniejące komponenty biblioteki standardowej.

Przykładowo większość kontenerów standardowych zyskuje na wsparciu dla **konstruktorów przenoszących opartych na rvalue references** — pozwala to szybko przenosić ciężkie obiekty lub przenosić zawartość kontenerów do nowej pamięci bez kosztownego kopiowania.

Komponenty biblioteki zostały tam, gdzie to miało sens, zaktualizowane o następujące cechy C++11 (lista nie jest wyczerpująca):

* rvalue references i związane z nimi wsparcie dla przenoszenia (move),
* wsparcie dla jednostek kodowania UTF‑16 i UTF‑32 (typy znakowe),
* szablony wariadyczne (w połączeniu z rvalue references umożliwiające perfect forwarding),
* wyrażenia stałoczasowe (`constexpr`),
* `decltype`,
* jawne `explicit` dla operatorów konwersji,
* funkcje zadeklarowane jako `= default` lub `= delete`.

Ponadto od czasu poprzedniego standardu powstało dużo kodu korzystającego ze standardowej biblioteki, co ujawniło obszary wymagające poprawy. Jednym z takich obszarów są **alokatory**. W C++11 wprowadzono dodatkowy, **zakresowy model alokatorów**, uzupełniający wcześniejszy model.

#### (C++14): heterogeniczne wyszukiwanie w kontenerach asocjacyjnych

C++14 rozszerza kontenery asocjacyjne (`std::map`, `std::set` i ich warianty) o możliwość wyszukiwania za pomocą typu innego niż typ klucza, o ile komparator potrafi porównać oba typy.

Przykładowo w `std::map<std::string, int>` można wywołać:

```cpp
std::map<std::string, int, std::less<>> mapa;

mapa["ala"] = 1;

auto it = mapa.find("ala"); // działa bez tworzenia std::string
```

Mechanizm ten pozwala:

* unikać kosztownych konwersji (np. `const char*` → `std::string`),
* wyszukiwać obiekty złożone po jednym polu bez tworzenia obiektu tymczasowego,
* pisać bardziej naturalny i wydajny kod.

Aby zachować kompatybilność wsteczną, heterogeniczne wyszukiwanie działa tylko wtedy, gdy komparator na to pozwala. Standardowe `std::less<>` i `std::greater<>` zostały w C++14 odpowiednio rozszerzone.

***

#### (C++14): drobne rozszerzenia biblioteki

C++14 wprowadza szereg mniejszych, ale praktycznych rozszerzeń w standardowej bibliotece:

##### `std::make_unique`

`std::make_unique<T>(args...)` tworzy obiekt typu `T` na stercie i zwraca `std::unique_ptr<T>` — bez konieczności pisania `new`.

Zamiast:

```cpp
std::unique_ptr<int> ptr(new int(42)); // jawne new — działa, ale...
```

Piszemy:

```cpp
auto ptr = std::make_unique<int>(42);  // bezpieczniej i czytelniej
```

W C++11/14 różnica nie jest tylko kosmetyczna. Przy przekazywaniu argumentów do funkcji kompilator może ewaluować ich wyrażenia w dowolnej kolejności. Jeśli jedno z wyrażeń rzuci wyjątek po tym jak `new` zaalokowało pamięć, ale przed przekazaniem jej do `unique_ptr` — pamięć wycieknie:

```cpp
// Potencjalny wyciek przy pechowej kolejności ewaluacji:
f(std::unique_ptr<A>(new A()), mozeRzucic());

// Bezpieczne — make_unique jest jedną niepodzielną operacją:
f(std::make_unique<A>(), mozeRzucic());
```

> **Uwaga:** od C++17 wyrażenia argumentów funkcji nie mogą się już „przeplatać” — każdy argument (razem z `new` i konstrukcją `unique_ptr`) jest w pełni obliczony przed rozpoczęciem kolejnego, więc ten konkretny wyciek już nie występuje. `make_unique` nadal jest jednak zalecany: nie powtarza nazwy typu i nie wymaga jawnego `new`.

`std::make_shared` (dostępne od C++11) działa analogicznie dla `shared_ptr`, a dodatkowo wykonuje **jedną alokację** zamiast dwóch — obiekt i licznik referencji są alokowane razem, co jest wydajniejsze.

***

##### `std::integral_constant` — operator wywołania

`std::integral_constant` zyskuje przeciążenie `operator()`, które zwraca wartość stałej:

```cpp
std::integral_constant<int, 7> c;
int x = c(); // x == 7
```

***

##### `std::integer_sequence` i aliasy (`index_sequence`, `make_index_sequence`)

Dodano narzędzia do reprezentowania sekwencji liczb całkowitych w czasie kompilacji — kluczowe dla metaprogramowania i pracy z param packami:

```cpp
template<std::size_t... I>
void foo(std::index_sequence<I...>);
```

***

##### Nowe funkcje globalne: `std::cbegin`, `std::cend`, `std::rbegin`, `std::rend`, `std::crbegin`, `std::crend`

Dodano stałe i odwrotne iteratory w formie funkcji globalnych:

```cpp
for (auto it = std::cbegin(v); it != std::cend(v); ++it) { ... }
```

***

##### Uzupełnienie (C++17): `std::size`, `std::empty`, `std::data`

C++17 dodaje trzy nowe funkcje globalne, analogiczne do istniejących `std::begin`/`std::end`:

```cpp
#include <iterator>

int tab[] = {1, 2, 3, 4, 5};
std::vector<int> v = {1, 2, 3};

std::size(tab);   // 5 — liczba elementów tablicy lub kontenera
std::size(v);     // 3

std::empty(v);    // false — czy kontener jest pusty
std::empty(tab);  // false

std::data(v);     // wskaźnik do pierwszego elementu (jak v.data())
std::data(tab);   // wskaźnik do pierwszego elementu tablicy
```

Pozwalają pisać kod generyczny działający zarówno dla tablic C-stylowych, jak i kontenerów STL, bez specjalizowania szablonów dla obu przypadków.

***

##### `std::exchange`

Funkcja przypisuje nową wartość i zwraca starą:

```cpp
#include <utility>

int x = 5;
int stara = std::exchange(x, 10); // stara == 5, x == 10
```

Typowe zastosowanie to konstruktor przenoszący, który „wyjmuje” zasób z obiektu źródłowego i zostawia go pustym:

```cpp
class Uchwyt
{
public:
    Uchwyt(Uchwyt&& inny) noexcept
        : wskaznik(std::exchange(inny.wskaznik, nullptr)) // przejmij wskaźnik i wyzeruj źródło
    {
    }

private:
    int* wskaznik = nullptr;
};
```

***

##### Nowe przeciążenia `std::equal`, `std::mismatch`, `std::is_permutation`

Dodano wersje przyjmujące **dwa zakresy** zamiast jednego zakresu i długości drugiego:

```cpp
std::equal(a.begin(), a.end(), b.begin(), b.end());
```

***

##### `std::is_final`

Nowy trait wykrywający, czy klasa została oznaczona jako `final`.

***

##### `std::quoted`

Manipulator strumieniowy umożliwiający bezpieczne wypisywanie i wczytywanie napisów zawierających spacje lub cudzysłowy:

```cpp
std::cout << std::quoted("ala ma kota");
```

***

#### (C++17): ulepszenia alokatorów i kontenerów

**Polymorphic memory resources (`std::pmr`)**

C++17 wprowadza nowy model zarządzania pamięcią w nagłówku `<memory_resource>`: **polimorficzne zasoby pamięci** (`std::pmr::*`).

Problem, który rozwiązują: w C++11/14 alokatory były częścią **typu** kontenera (`std::vector<int, MojAlokator>`). Oznaczało to, że `std::vector<int>` i `std::vector<int, MojAlokator>` to **dwa różne typy** — niemożliwe do przekazania do tej samej funkcji bez szablonów.

`std::pmr` oddziela alokator od typu kontenera. Kontener zapamiętuje wskaźnik do `std::pmr::memory_resource` (interfejs polimorficzny), a nie typ alokatora:

```cpp
#include <memory_resource>
#include <vector>

// Bufor na stosie — żadnych alokacji na stercie
std::byte bufor[1024];
std::pmr::monotonic_buffer_resource zasob(bufor, sizeof(bufor));

// Wektor używający pamięci ze stosu — ale jego typ to nadal std::pmr::vector<int>
std::pmr::vector<int> v(&zasob);
v.push_back(1);
v.push_back(2);
```

`std::pmr::vector<T>` to alias dla `std::vector<T, std::pmr::polymorphic_allocator<T>>`. Możemy przekazywać takie kontenery do funkcji przyjmujących `std::pmr::vector<int>` niezależnie od tego, jaki zasób pamięci jest aktualnie używany.

Dostępne standardowe zasoby pamięci:

* `std::pmr::monotonic_buffer_resource` — szybka alokacja z bufora, bez możliwości zwalniania pojedynczych obiektów (wszystko zwalniane naraz),
* `std::pmr::unsynchronized_pool_resource` — pula pamięci bez synchronizacji wątków,
* `std::pmr::synchronized_pool_resource` — pula pamięci bezpieczna wątkowo,
* `std::pmr::null_memory_resource()` — zawsze rzuca `std::bad_alloc` (przydatne do testowania, czy kontener nie alokuje nieoczekiwanie).

##### Nowe operacje na mapach: `try_emplace` i `insert_or_assign`

C++17 dodaje do `std::map` i `std::unordered_map` dwie nowe metody:

`try_emplace` — wstawia element **tylko jeśli klucz nie istnieje**, konstruując wartość bezpośrednio w miejscu (bez zbędnych kopii ani przeniesień w przypadku, gdy klucz już istnieje):

```cpp
std::map<std::string, std::vector<int>> m;

// Jeśli "klucz" nie istnieje — konstruuje vector w miejscu
// Jeśli "klucz" istnieje — nic nie robi, nie niszczy argumentów
m.try_emplace("klucz", std::initializer_list<int>{1, 2, 3});
```

Przed C++17 używano `insert` lub `emplace`, które mogły konstruować obiekt wartości nawet jeśli klucz już istniał, a następnie go niszczyć.

`insert_or_assign` — wstawia element jeśli klucz nie istnieje, lub **nadpisuje wartość** jeśli klucz istnieje. Zwraca parę `{iterator, bool}` (podobnie jak `insert`), gdzie `bool` oznacza czy nastąpiło wstawienie (`true`) czy nadpisanie (`false`):

```cpp
auto [it, wstawiono] = m.insert_or_assign("klucz", nowaWartosc);
```

Przed C++17 osiągano ten efekt przez `operator[]`, ale `operator[]` wymaga, żeby typ wartości miał konstruktor domyślny — `insert_or_assign` nie ma tego wymagania.

***

##### Uzupełnienie (C++20): `std::erase` i `std::erase_if`

Usuwanie elementów z kontenerów sekwencyjnych wymagało przed C++20 idiomatycznego zapisu zwanego _erase-remove idiom_:

```cpp
// C++11/17 — usunięcie wszystkich wartości 42 z wektora
v.erase(std::remove(v.begin(), v.end(), 42), v.end());
```

C++20 wprowadza wolnostojące funkcje upraszczające ten wzorzec:

```cpp
#include <vector>

std::vector<int> v = {1, 2, 3, 2, 4, 2};

std::erase(v, 2);           // usuwa wszystkie elementy równe 2
// v == {1, 3, 4}

std::erase_if(v, [](int x) { return x % 2 == 0; }); // usuwa parzyste
```

`std::erase` i `std::erase_if` działają dla większości standardowych kontenerów sekwencyjnych: `std::vector`, `std::list`, `std::deque`, `std::string`. Dla kontenerów asocjacyjnych (`std::map`, `std::set`) działa tylko `std::erase_if`.

***

##### Uzupełnienie (C++20): `contains()` dla kontenerów asocjacyjnych

C++20 dodaje metodę `contains()` do **wszystkich kontenerów asocjacyjnych**:

* `std::map`
* `std::unordered_map`
* `std::set`
* `std::unordered_set`

Przed C++20 sprawdzenie, czy klucz istnieje, wymagało użycia `find()` lub `count()`:

```cpp
std::map<std::string, int> m = {{"ala", 1}, {"ola", 2}};

// C++11/17 — niewygodne
if (m.find("ala") != m.end()) { /* ... */ }
if (m.count("ala") > 0)       { /* ... */ }

// C++20 — czytelne i jednoznaczne
if (m.contains("ala")) { /* ... */ }
```

***

##### Uzupełnienie (C++20): kontenery i algorytmy constexpr

C++20 pozwala używać wielu kontenerów i algorytmów w kontekście `constexpr`, np.:

```cpp
constexpr auto suma = []() {
    std::vector<int> v = {1, 2, 3};
    int s = 0;
    for (int x : v) s += x;
    return s;
}();
// suma == 6, obliczone w czasie kompilacji
```

Dotyczy to m.in. `std::vector`, `std::string`, `std::array` oraz większości algorytmów z `<algorithm>` — pod warunkiem, że nie wykonują operacji niedozwolonych w `constexpr` (np. operacji na plikach czy wątkach).

##### Uzupełnienie (C++23): `allocate_at_least`

Alokator często musi przydzielić **więcej** pamięci niż zażądano (np. z powodu rozmiaru bloku), ale `allocate(n)` nie informuje o tej nadwyżce. C++23 dodaje `allocate_at_least(n)`, która zwraca wskaźnik **oraz** liczbę elementów, które faktycznie się zmieściły. Kontenery (np. `std::vector`, `std::string`) mogą dzięki temu wykorzystać nadwyżkę jako dodatkową pojemność:

```cpp
std::allocator<int> alokator;

// Prosimy o miejsce na co najmniej 10 elementów.
auto wynik = alokator.allocate_at_least(10);
// wynik.ptr   — wskaźnik na przydzieloną pamięć,
// wynik.count — liczba elementów, które faktycznie się zmieszczą (>= 10).

alokator.deallocate(wynik.ptr, wynik.count); // zwalniamy tyle, ile przydzielono
```

***

#### (C++17): `std::string_view`

Funkcje przyjmujące napisy w C++ miały przed C++17 problem z wydajnością: przyjmowanie `const std::string&` wymuszało tworzenie obiektu `std::string` gdy przekazywano literał lub `const char*`, co wiązało się z alokacją pamięci.

```cpp
// C++11/14 — każde wywołanie z literałem alokuje std::string
void wypisz(const std::string& s) { std::cout << s; }

wypisz("hello");        // alokacja: tworzy tymczasowy std::string
wypisz(bufor, dlugosc); // niemożliwe bez konwersji
```

C++17 wprowadza `std::string_view` (nagłówek `<string_view>`) — **lekki, niewłaścicielski widok** na sekwencję znaków. Wewnętrznie przechowuje tylko wskaźnik i długość, bez alokacji i bez kopiowania danych:

```cpp
#include <string_view>

void wypisz(std::string_view s)
{
    std::cout << s;
}

std::string str = "hello";
const char* cstr = "world";

wypisz(str);            // brak kopii — widok na dane str
wypisz(cstr);           // brak kopii — widok na literał
wypisz("inline");       // brak kopii — widok na literał
wypisz({"abcdef", 3});  // widok na pierwsze 3 znaki literału
```

`std::string_view` obsługuje większość operacji `std::string` niemodyfikujących danych: `size()`, `empty()`, `substr()`, `find()`, operator `[]`, iteratory.

Od C++20 zarówno `std::string_view`, jak i `std::string` zyskują metody `starts_with()` i `ends_with()`:

```cpp
std::string_view sv = "hello world";

sv.starts_with("hello"); // true
sv.ends_with("world");   // true

std::string s = "plik.txt";
s.ends_with(".txt");     // true
```

Literał `"tekst"sv` (C++17) tworzy `std::string_view` bez kopiowania danych:

```cpp
using namespace std::string_view_literals;

auto widok = "hello"sv; // std::string_view
```

**Ważne ograniczenia:**

* `std::string_view` **nie jest właścicielem** danych — musi istnieć oryginalny obiekt przez cały czas życia widoku,
* **nie jest null-terminated** — nie można przekazać `string_view.data()` do funkcji C oczekujących `const char*` bez sprawdzenia,
* nie nadaje się do przechowywania — tylko do przekazywania jako parametr funkcji.

```cpp
std::string_view niebezpieczne()
{
    std::string s = "hello";
    return s; // kompiluje się, ale zwraca zwisający widok: 's' jest niszczone przy wyjściu z funkcji
}
```

**Zalecenie:** używaj `std::string_view` jako typ parametru funkcji wszędzie tam, gdzie wcześniej używałeś `const std::string&` i nie potrzebujesz własności nad danymi.

##### (C++23): `contains`, `resize_and_overwrite` i inne zmiany w napisach

**`contains()`** — `std::string` i `std::string_view` mają wreszcie metodę sprawdzającą, czy napis zawiera fragment (przyjmuje `char`, `std::string_view` lub `const char*`). Zastępuje niewygodne porównanie `find(...) != npos`:

```cpp
std::string tekst = "Ala ma kota";

if (tekst.contains("kota"))   // C++23
{
    // ...
}

// Wcześniej:
if (tekst.find("kota") != std::string::npos)
{
    // ...
}
```

**`resize_and_overwrite()`** — `resize(n)` zapełnia nowe znaki zerami, co jest marnotrawstwem, gdy za chwilę i tak zapiszemy tam dane (np. funkcją z biblioteki C). Nowa metoda przekazuje do funkcji wskaźnik na bufor i maksymalny rozmiar; funkcja zapisuje dane i **zwraca liczbę zapisanych znaków**, która staje się nowym rozmiarem napisu:

```cpp
#include <cstdio>
#include <string>

std::string tekst;

tekst.resize_and_overwrite(32, [](char* dane, std::size_t pojemnosc)
{
    // snprintf zapisuje wynik bezpośrednio w buforze napisu — bez wcześniejszego zerowania.
    return static_cast<std::size_t>(std::snprintf(dane, pojemnosc, "x = %d", 42));
});
// tekst == "x = 42", tekst.size() == 6
```

Pozostałe zmiany:

* `std::string(nullptr)` i `std::string_view(nullptr)` są teraz **usunięte** — błąd kompilacji zamiast niezdefiniowanego zachowania w czasie działania,
* `substr()` wywołane na obiekcie tymczasowym (r-wartości) może wykorzystać jego pamięć zamiast kopiować: `std::move(duzyNapis).substr(0, 5)`,
* `std::string_view` ma jawny konstruktor z zakresu ciągłego (np. `std::vector<char>`): `std::string_view widok(wektorZnakow);`.

***

#### (C++17): `std::optional`

Funkcje, które mogą nie zwrócić sensownej wartości, miały przed C++17 kilka nieeleganckich rozwiązań:

```cpp
// Zwracanie wartości sentinel (magiczna wartość oznaczająca brak wyniku)
int znajdz(const std::vector<int>& v, int x); // zwraca -1 gdy nie znaleziono

// Zwracanie przez wskaźnik (nullptr = brak wyniku)
const Rekord* znajdz(const Baza& db, int id);

// Parametr wyjściowy + bool
bool znajdz(const std::vector<int>& v, int x, int& wynik);
```

Każde z tych podejść ma wady: wartości sentinel są nieczytelne, wskaźniki sugerują dynamiczną alokację, parametry wyjściowe zaburzają czytelność kodu.

C++17 wprowadza `std::optional<T>` (nagłówek `<optional>`) — typ, który **może, ale nie musi** zawierać wartość:

```cpp
#include <optional>

std::optional<int> znajdz(const std::vector<int>& v, int x)
{
    for (std::size_t i = 0; i < v.size(); ++i)
        if (v[i] == x) return static_cast<int>(i);     // zwraca wartość
    return std::nullopt;                                 // zwraca brak wartości
}

auto wynik = znajdz({1, 2, 3}, 2);

if (wynik)                          // sprawdzenie czy wartość istnieje
    std::cout << *wynik;            // wyłuskanie wartości

// Alternatywnie:
std::cout << wynik.value_or(-1);    // zwraca wartość lub -1 jeśli brak
```

**Podstawowe operacje:**

```cpp
std::optional<int> a = 42;
std::optional<int> b;               // puste — std::nullopt

a.has_value();  // true
b.has_value();  // false

*a;             // 42 — wyłuskanie (niezdefiniowane gdy puste)
a.value();      // 42 — z sprawdzeniem (rzuca std::bad_optional_access gdy puste)
a.value_or(0);  // 42
b.value_or(0);  // 0
```

`std::optional<T>` przechowuje wartość **wewnętrznie** (bez alokacji na stercie) — jest to tzw. typ z semantyką wartości, bezpieczny i wydajny.

> **Uwaga:** w C++17–C++23 `std::optional<T&>` (opcjonalna referencja) jest niedozwolone. C++26 to zmienia — patrz sekcja „(C++26): `optional<T&>` i `optional` jako zakres” na końcu tej części. Użyj `std::optional<std::reference_wrapper<T>>` jeśli naprawdę potrzebujesz.

##### (C++23): operacje monadyczne

Wynik funkcji zwracającej `std::optional` często trzeba przekazać do kolejnej takiej funkcji, a każda z nich może zwrócić „brak wartości”. W C++17 kończyło się to zagnieżdżonymi `if`. C++23 dodaje trzy funkcje składowe, które pozwalają zapisać taki ciąg kroków w jednym wyrażeniu:

* `and_then(f)` — jeśli `optional` ma wartość, wywołuje `f(wartość)` (funkcja `f` sama zwraca `optional`) i zwraca jej wynik; jeśli jest pusty — zwraca pusty `optional`,
* `transform(f)` — jeśli ma wartość, wywołuje `f(wartość)` (zwykła funkcja) i pakuje wynik w `optional`; jeśli jest pusty — zwraca pusty `optional`,
* `or_else(f)` — jeśli jest **pusty**, wywołuje `f()` (zwraca `optional`); jeśli ma wartość — zwraca go bez zmian.

```cpp
struct Uzytkownik
{
    std::string imie;
    std::optional<std::string> email; // użytkownik może nie mieć adresu e-mail
};

std::optional<Uzytkownik> znajdzUzytkownika(int id); // zwraca pusty optional, gdy nie ma takiego id

// C++17 — zagnieżdżone sprawdzanie:
std::size_t dlugoscAdresu = 0;
auto uzytkownik = znajdzUzytkownika(1);
if (uzytkownik && uzytkownik->email)
{
    dlugoscAdresu = uzytkownik->email->size();
}

// C++23 — ciąg operacji; pierwszy brak wartości przerywa cały łańcuch:
std::size_t dlugosc = znajdzUzytkownika(1)
    .and_then([](const Uzytkownik& u) { return u.email; })              // optional<Uzytkownik> -> optional<string>
    .transform([](const std::string& adres) { return adres.size(); })   // optional<string> -> optional<size_t>
    .value_or(0);                                                       // brak wartości na dowolnym etapie -> 0

// or_else: wartość zastępcza, gdy użytkownika nie znaleziono
auto gosc = znajdzUzytkownika(99).or_else([]
{
    return std::optional<Uzytkownik>{ Uzytkownik{ "gosc", std::nullopt } };
});
```

Te same trzy operacje (plus `transform_error`) ma `std::expected` — patrz sekcja o `std::expected` poniżej.

##### (C++26): `optional<T&>` i `optional` jako zakres

**Opcjonalna referencja.** Funkcja, która „może nie znaleźć obiektu” i ma zwrócić **referencję** do istniejącego obiektu, musiała w C++17–C++23 zwracać wskaźnik (`T*`, gdzie `nullptr` oznacza brak) albo kłopotliwe `std::optional<std::reference_wrapper<T>>`. C++26 pozwala użyć bezpośrednio `std::optional<T&>`:

```cpp
#include <map>
#include <optional>
#include <string>

// Zwraca referencję do wartości w mapie albo "brak", jeśli klucza nie ma
std::optional<std::string&> znajdz(std::map<int, std::string>& mapa, int klucz)
{
    auto it = mapa.find(klucz);
    if (it == mapa.end())
    {
        return std::nullopt;               // brak wartości
    }
    return it->second;                     // referencja do elementu mapy (nie kopia!)
}

int main()
{
    std::map<int, std::string> mapa = {{1, "ala"}, {2, "ola"}};

    if (auto w = znajdz(mapa, 2))
    {
        *w = "ela";                        // zapis przez opcjonalną referencję zmienia element mapy
    }
}
```

Różnice względem `std::optional<T>`:

* `optional<T&>` **nie przechowuje** obiektu — działa jak wskaźnik, który „wie”, że bywa pusty (jest bezpieczniejszą wersją niewłaścicielskiego `T*`),
* przypisanie jednego `optional<T&>` do drugiego **przywiązuje referencję do innego obiektu** (a nie kopiuje wartości do starego),
* dostępne są te same operacje: `value`, `value_or`, `has_value` oraz operacje monadyczne `and_then`, `transform`, `or_else`.

**`optional` jako zakres.** `std::optional` ma teraz `begin()` i `end()` — jest zakresem zawierającym **zero lub jeden** element. Pozwala to użyć go w pętli `for` oraz w algorytmach i widokach zakresów. Szczególnie przydatne jest „spłaszczenie” sekwencji opcjonalnych wartości:

```cpp
std::vector<std::optional<int>> wyniki = {1, std::nullopt, 3, std::nullopt, 5};

int suma = 0;
for (int x : wyniki | std::views::join)    // join pomija puste optional; zostają: 1, 3, 5
{
    suma += x;
}
// suma == 9

std::optional<int> a = 7;
for (int x : a)                            // pętla wykona się raz (a ma wartość); dla pustego nie wykona się wcale
{
    std::cout << x << "\n";
}
```

> **Dostępność:** GCC 16 (`-std=c++26`).

***

#### (C++17): `std::variant`

`std::variant<T1, T2, ...>` (nagłówek `<variant>`) to **bezpieczna typowo unia** — przechowuje dokładnie jedną wartość spośród podanych typów i zawsze wie, który typ aktualnie przechowuje.

W C++03/11 unie (`union`) pozwalały przechowywać różne typy w tej samej pamięci, ale nie śledziły który typ jest aktywny — dostęp do złego pola to niezdefiniowane zachowanie. `std::variant` rozwiązuje ten problem:

```cpp
#include <variant>

std::variant<int, double, std::string> v;

v = 42;                             // przechowuje int
std::get<int>(v);                   // 42

v = 3.14;                           // przechowuje double
std::get<double>(v);                // 3.14

v = std::string("hello");           // przechowuje string
std::get<std::string>(v);           // "hello"

std::get<int>(v);                   // rzuca std::bad_variant_access — aktywny typ to string
```

**Sprawdzanie aktywnego typu:**

```cpp
std::holds_alternative<int>(v);     // false — aktywny typ to string
v.index();                          // 2 — indeks aktywnego typu (string jest trzeci)
```

**`std::visit` — odwiedzanie wartości:**

Najczystszy sposób obsługi wszystkich możliwych typów to `std::visit` z funktorem lub lambdą:

```cpp
std::visit([](auto&& val)
{
    std::cout << val;
}, v);
```

Można też przekazać obiekt z przeciążonymi `operator()` dla każdego typu:

```cpp
struct Odwiedzajacy
{
    void operator()(int i)         { std::cout << "int: " << i; }
    void operator()(double d)      { std::cout << "double: " << d; }
    void operator()(std::string s) { std::cout << "string: " << s; }
};

std::visit(Odwiedzajacy{}, v);
```

**Typowe zastosowania:**

* wynik funkcji, który może być wartością lub błędem (alternatywa dla wyjątków),
* węzły drzewa AST w kompilatorach i parserach,
* komunikaty protokołu sieciowego różnych typów,
* zastąpienie hierarchii klas wirtualnych gdy typy są znane z góry.

> **Uwaga:** `std::variant` nigdy nie jest pusty — zawsze przechowuje wartość jednego z typów. Wyjątkiem jest stan `valueless_by_exception` po nieudanej operacji przypisania.

***

#### (C++17): `std::any`

`std::any` (nagłówek `<any>`) przechowuje **pojedynczą wartość dowolnego typu** z możliwością sprawdzenia typu w czasie wykonywania. W przeciwieństwie do `std::variant` nie wymaga z góry listy dopuszczalnych typów:

```cpp
#include <any>

std::any a = 42;                    // przechowuje int
std::any b = std::string("hello");  // przechowuje string
std::any c = 3.14;                  // przechowuje double

std::any_cast<int>(a);              // 42
std::any_cast<int>(b);              // rzuca std::bad_any_cast — aktywny typ to string

a.type() == typeid(int);            // true
a.has_value();                      // true

a.reset();                          // czyści wartość
a.has_value();                      // false
```

**Kiedy używać `std::any`, a kiedy `std::variant`:**

* `std::variant` — gdy zestaw możliwych typów jest **znany z góry**; bezpieczniejszy, szybszy, sprawdzany w czasie kompilacji. Preferowany wybór.
* `std::any` — gdy zestaw typów jest **nieznany z góry** lub zmienny (np. system wtyczek, ogólne kontenery konfiguracji, interfejsy skryptowe).

> **Uwaga o wydajności:** `std::any` może alokować pamięć na stercie dla większych obiektów (implementacje zwykle stosują optymalizację małych obiektów dla typów do kilkunastu bajtów). `std::variant` nigdy nie alokuje.

***

#### (C++17): `std::byte`

Przed C++17 do reprezentowania surowych danych binarnych używano `char` lub `unsigned char`. Powodowało to niejednoznaczność — `char` służy zarówno do przechowywania znaków, jak i surowych bajtów danych:

```cpp
char bufor[1024]; // czy to tekst czy surowe dane?
```

C++17 wprowadza `std::byte` (nagłówek `<cstddef>`) — typ semantycznie reprezentujący **bajt danych**, nie znak:

```cpp
#include <cstddef>

std::byte b{0xFF};
std::byte bufor[1024]; // jasno: surowe dane, nie tekst
```

`std::byte` obsługuje tylko operacje bitowe — celowo nie obsługuje arytmetyki ani konwersji do/z typów całkowitych bez jawnego rzutowania:

```cpp
std::byte a{0b1010};
std::byte b{0b1100};

a | b;              // 0b1110 — OR bitowy
a & b;              // 0b1000 — AND bitowy
a ^ b;              // 0b0110 — XOR bitowy
~a;                 // negacja bitowa
a << 1;             // przesunięcie

int x = a;          // błąd — brak niejawnej konwersji
int y = std::to_integer<int>(a); // OK — jawna konwersja
```

Używaj `std::byte` wszędzie tam, gdzie masz do czynienia z surowymi danymi binarnymi (bufory sieciowe, serializacja, operacje na plikach binarnych) — zamiast `char*` lub `unsigned char*`. Poprawia to czytelność i eliminuje przypadkowe traktowanie danych binarnych jako tekstu.

***

#### (C++17): `std::uncaught_exceptions`

C++03 dostarczał funkcję `std::uncaught_exception()` (liczba pojedyncza), która zwracała `bool` — `true` jeśli w toku było rozwijanie stosu z powodu wyjątku. Używano jej głównie w destruktorach, żeby nie rzucać wyjątku podczas obsługi innego wyjątku (co kończy program przez `std::terminate()`).

Problem pojawia się przy zagnieżdżonych wyjątkach i przy `std::exception_ptr` — `uncaught_exception()` nie potrafiła odróżnić sytuacji gdy jest jeden wyjątek od sytuacji gdy jest ich wiele.

C++17 zastępuje ją funkcją `std::uncaught_exceptions()` (liczba mnoga), która zwraca **liczbę** aktywnych, nieprzechwyconych wyjątków:

```cpp
#include <exception>

struct Straznik
{
    int poziom = std::uncaught_exceptions(); // zapamiętaj liczbę wyjątków przy tworzeniu

    ~Straznik()
    {
        if (std::uncaught_exceptions() > poziom)
        {
            // destruktor wywołany podczas obsługi wyjątku — nie rzucaj
        }
        else
        {
            // destruktor wywołany normalnie — można rzucać
        }
    }
};
```

`std::uncaught_exception()` (stara wersja) została oznaczona jako przestarzała w C++17 i usunięta w C++20.

***

#### (C++17): Iteratory ciągłe (contiguous iterators)

C++11 definiował kilka kategorii iteratorów: input, forward, bidirectional, random access. Brakowało jednak formalnej kategorii dla iteratorów gwarantujących, że elementy leżą **w ciągłym obszarze pamięci** (jak w tablicy lub `std::vector`).

C++17 dodaje kategorię **contiguous iterator** — iterator, dla którego zachodzi:

```cpp
adres(*(it + n)) == adres(*it) + n * sizeof(element)
```

Ciągłość pamięci gwarantują: `std::vector`, `std::array`, `std::string`, `std::string_view` oraz tablice C-stylowe.

Praktyczne znaczenie: kod może teraz formalnie stwierdzić, że dane leżą w ciągłym bloku pamięci i bezpiecznie przekazać wskaźnik do API C:

```cpp
std::vector<int> v = {1, 2, 3};

// Bezpieczne — vector gwarantuje ciągłość (contiguous iterator)
int* ptr = v.data();
funkcjaC(ptr, v.size());
```

C++20 sformalizował to jeszcze bardziej, wprowadzając koncepty `std::contiguous_iterator` i `std::contiguous_range`.

***

#### (C++17): Biblioteka systemu plików (`<filesystem>`)

C++17 wprowadza bibliotekę `<filesystem>` (bazującą na `boost::filesystem`), która dostarcza przenośne API do operacji na plikach i katalogach. Przed C++17 operacje na systemie plików wymagały funkcji zależnych od platformy (`stat`, `opendir` na POSIX lub `FindFirstFile` na Windows).

**Podstawowy typ — `std::filesystem::path`:**

```cpp
#include <filesystem>
namespace fs = std::filesystem;

fs::path p = "/home/user/dokument.txt";

p.filename();       // "dokument.txt"
p.stem();           // "dokument"
p.extension();      // ".txt"
p.parent_path();    // "/home/user"
p.parent_path() / "podkatalog";   // "/home/user/podkatalog" — łączenie ścieżek przez /
```

**Operacje na plikach i katalogach:**

```cpp
fs::exists(p);                          // czy plik/katalog istnieje
fs::is_regular_file(p);                 // czy to zwykły plik
fs::is_directory(p);                    // czy to katalog
fs::file_size(p);                       // rozmiar pliku w bajtach
fs::last_write_time(p);                 // czas ostatniej modyfikacji

fs::create_directory("nowy_katalog");   // utwórz katalog
fs::create_directories("a/b/c");        // utwórz całą ścieżkę
fs::copy(src, dst);                     // kopiuj plik
fs::rename(src, dst);                   // przenieś/zmień nazwę
fs::remove(p);                          // usuń plik
fs::remove_all(p);                      // usuń katalog rekurencyjnie
```

**Iteracja po katalogu:**

```cpp
for (const auto& wpis : fs::directory_iterator("katalog"))
{
    std::cout << wpis.path() << "\n";
}

// Rekurencyjnie:
for (const auto& wpis : fs::recursive_directory_iterator("katalog"))
{
    if (wpis.is_regular_file())
        std::cout << wpis.path() << "\n";
}
```

**Obsługa błędów:**

Funkcje biblioteki mają dwa warianty — rzucający wyjątek i z kodem błędu:

```cpp
std::error_code ec;
fs::exists(p, ec);  // nie rzuca wyjątku — błąd w ec
if (ec) { /* obsłuż błąd */ }
```

***

#### (C++17): Równoległe algorytmy STL

C++17 rozszerza algorytmy z `<algorithm>`, `<numeric>` i `<memory>` o **polityki wykonania** (_execution policies_), pozwalające uruchamiać je równolegle bez ręcznego zarządzania wątkami:

```cpp
#include <algorithm>
#include <execution>
#include <vector>

std::vector<int> v(1'000'000);

// Sekwencyjnie (domyślne zachowanie jak dotychczas)
std::sort(std::execution::seq, v.begin(), v.end());

// Równolegle — kompilator/biblioteka zarządza wątkami
std::sort(std::execution::par, v.begin(), v.end());

// Równolegle z wektoryzacją SIMD
std::sort(std::execution::par_unseq, v.begin(), v.end());
```

**Trzy standardowe polityki:**

* `std::execution::seq` — sekwencyjne, bez równoległości (jak przed C++17),
* `std::execution::par` — równoległe wykonanie na wielu wątkach,
* `std::execution::par_unseq` — równoległe i wektoryzowane (SIMD); funkcja nie może używać mutexów ani alokować pamięci.

Większość algorytmów STL obsługuje polityki wykonania, m.in.: `std::sort`, `std::for_each`, `std::transform`, `std::reduce`, `std::find`, `std::count`, `std::copy`, `std::fill`.

**Ważne uwagi:**

* Przy `par` i `par_unseq` operacje na współdzielonych danych muszą być bezpieczne wątkowo — biblioteka nie dodaje synchronizacji automatycznie.
* Rzeczywiste przyspieszenie zależy od implementacji biblioteki standardowej i sprzętu. Na małych danych narzut tworzenia wątków może być większy niż zysk.
* Wsparcie kompilatorów: GCC wymaga linkowania z `-ltbb` (Intel TBB), MSVC ma wbudowane wsparcie, Clang ma częściowe wsparcie.

***

#### (C++17): Matematyczne funkcje specjalne (`<cmath>`)

C++17 dodaje do nagłówka `<cmath>` zestaw **specjalnych funkcji matematycznych** używanych w fizyce, inżynierii i statystyce. Przed C++17 były dostępne tylko przez biblioteki zewnętrzne (Boost.Math) lub funkcje specyficzne dla platformy.

Dodane funkcje (wybór najważniejszych):

**Funkcje Bessela** — rozwiązania równania Bessela, używane w analizie falowej, elektromagnetyzmie i mechanice kwantowej:

```cpp
std::cyl_bessel_j(n, x);   // funkcja Bessela pierwszego rodzaju
std::cyl_bessel_y(n, x);   // funkcja Bessela drugiego rodzaju
std::cyl_bessel_i(n, x);   // zmodyfikowana funkcja Bessela pierwszego rodzaju
std::cyl_bessel_k(n, x);   // zmodyfikowana funkcja Bessela drugiego rodzaju
std::sph_bessel(n, x);     // sferyczna funkcja Bessela
```

**Całki eliptyczne** — używane w mechanice (ruch wahadła, orbity) i elektrodynamice:

```cpp
std::comp_ellint_1(k);     // pełna całka eliptyczna pierwszego rodzaju
std::comp_ellint_2(k);     // pełna całka eliptyczna drugiego rodzaju
std::ellint_1(k, phi);     // niezupełna całka eliptyczna pierwszego rodzaju
std::ellint_2(k, phi);     // niezupełna całka eliptyczna drugiego rodzaju
```

**Inne funkcje:**

```cpp
std::beta(x, y);           // funkcja beta Eulera
std::legendre(n, x);       // wielomiany Legendre'a
std::hermite(n, x);        // wielomiany Hermite'a
std::laguerre(n, x);       // wielomiany Laguerre'a
std::riemann_zeta(x);      // funkcja dzeta Riemanna
std::expint(x);            // całka wykładnicza
```

> **Nota:** funkcje te są przeznaczone dla kodu naukowego i inżynierskiego. W typowych aplikacjach biznesowych lub systemowych rzadko są potrzebne.

***

#### (C++20): `std::span`

`std::span<T>` (nagłówek `<span>`) to **niewłaścicielski widok** na ciągły obszar pamięci — analogiczny do `std::string_view`, ale dla dowolnych typów, nie tylko znaków. W przeciwieństwie do `std::string_view`, `std::span` pozwala **modyfikować** elementy.

Przed C++20 funkcje przyjmujące tablice lub wektory miały problem z ujednoliceniem interfejsu — trzeba było pisać wiele przeciążeń lub przyjmować parę wskaźnik+rozmiar:

```cpp
// C++11/17 — trzy różne przeciążenia dla tego samego zadania
void przetwarzaj(const std::vector<int>& v);
void przetwarzaj(const int* ptr, std::size_t n);
void przetwarzaj(std::array<int, 5>& arr);
```

C++20 rozwiązuje to przez `std::span`:

```cpp
#include <span>

void przetwarzaj(std::span<int> dane)
{
    for (int& x : dane)
        x *= 2;
}

std::vector<int> v = {1, 2, 3};
int tab[] = {4, 5, 6};
std::array<int, 3> arr = {7, 8, 9};

przetwarzaj(v);    // działa
przetwarzaj(tab);  // działa
przetwarzaj(arr);  // działa
```

**Rozmiar statyczny i dynamiczny:**

`std::span` może mieć rozmiar znany w czasie kompilacji (_static extent_) lub w czasie wykonywania (_dynamic extent_):

```cpp
std::span<int>       dynamiczny = v;    // rozmiar znany w runtime
std::span<int, 3>    statyczny  = arr;  // rozmiar 3 znany w czasie kompilacji
```

**Podzakresy:**

```cpp
std::span<int> s(v);

s.first(2);        // pierwsze 2 elementy
s.last(2);         // ostatnie 2 elementy
s.subspan(1, 2);   // elementy od indeksu 1, długość 2
```

**Ważne:** `std::span` nie jest właścicielem danych — oryginalny kontener musi żyć przez cały czas życia `span`. Modyfikacje przez `span` modyfikują oryginalne dane.

> **Zalecenie:** używaj `std::span<T>` jako parametru funkcji wszędzie tam, gdzie wcześniej przyjmowałeś parę `(T*, size_t)` lub gdzie pisałeś wielokrotne przeciążenia dla różnych kontenerów ciągłych.

***

#### (C++20): `std::bit_cast`

Reinterpretacja bitowej reprezentacji jednego typu jako innego typu była przed C++20 możliwa przez `memcpy` lub przez `reinterpret_cast` na wskaźnikach — obie metody są nieeleganckie, a druga jest technicznie niezdefiniowanym zachowaniem w wielu przypadkach (naruszenie strict aliasing).

C++20 wprowadza `std::bit_cast<To>(from)` (nagłówek `<bit>`) — bezpieczną, `constexpr`-kompatybilną reinterpretację bitową:

```cpp
#include <bit>
#include <cstdint>

float f = 1.0f;

// Pobierz bitową reprezentację float jako uint32_t
uint32_t bits = std::bit_cast<uint32_t>(f); // 0x3F800000

// Odwrotnie
float z_powrotem = std::bit_cast<float>(bits); // 1.0f
```

Wymagania:

* `sizeof(To) == sizeof(From)` — typy muszą mieć ten sam rozmiar,
* oba typy muszą być **trivially copyable**,
* wynik jest `constexpr` jeśli oba typy są odpowiednie.

Typowe zastosowania:

* inspekcja reprezentacji IEEE 754 liczb zmiennoprzecinkowych,
* niskopoziomowe protokoły sieciowe i serializacja,
* implementacje algorytmów korzystających z reprezentacji bitowej (np. szybki odwrotny pierwiastek kwadratowy).

```cpp
// Klasyczny przykład: sprawdzenie bitu znaku float
float f = -3.14f;
uint32_t bits = std::bit_cast<uint32_t>(f);
bool ujemna = (bits >> 31) & 1; // true
```

##### Uzupełnienie (C++23): `std::start_lifetime_as`

`std::bit_cast` **kopiuje** bajty do nowego obiektu. Czasem chcemy jednak traktować bufor (np. wczytany z pliku lub sieci) jako gotowy obiekt, bez kopiowania. Zwykłe `reinterpret_cast` formalnie jest tu niezdefiniowanym zachowaniem — w buforze nie ma żadnego obiektu tego typu, więc nie zaczął się jego czas życia.

`std::start_lifetime_as<T>(wskaźnik)` (nagłówek `<memory>`) mówi kompilatorowi: „w tym miejscu pamięci **istnieje** obiekt typu `T`” i zwraca poprawny wskaźnik `T*`. Działa dla typów o niejawnym czasie życia (ang. _implicit-lifetime types_) — w praktyce prostych struktur bez konstruktorów i destruktorów (można to sprawdzić cechą `std::is_implicit_lifetime`):

```cpp
struct Naglowek
{
    std::uint32_t identyfikator;
    std::uint32_t rozmiar;
};

alignas(Naglowek) std::byte bufor[sizeof(Naglowek)]; // bajty wczytane z pliku
// ... wczytanie danych do bufora ...

// Bufor staje się obiektem Naglowek — bez kopiowania i bez niezdefiniowanego zachowania.
Naglowek* naglowek = std::start_lifetime_as<Naglowek>(bufor);
```

Dla tablic obiektów służy `std::start_lifetime_as_array<T>(wskaźnik, liczba)`.

***

#### (C++20): Operacje bitowe (`<bit>`)

C++20 dodaje nagłówek `<bit>` z zestawem funkcji do operacji na bitowej reprezentacji liczb całkowitych bez znaku. Przed C++20 operacje te wymagały implementacji zależnych od kompilatora (np. `__builtin_popcount` w GCC) lub ręcznego pisania algorytmów.

**Liczenie bitów:**

```cpp
#include <bit>
#include <cstdint>

uint32_t x = 0b1010'1100u;

std::popcount(x);        // 4 — liczba bitów ustawionych na 1
std::countl_zero(x);     // liczba zer wiodących (od lewej)
std::countl_one(x);      // liczba jedynek wiodących (od lewej)
std::countr_zero(x);     // liczba zer końcowych (od prawej)
std::countr_one(x);      // liczba jedynek końcowych (od prawej)
```

**Potęgi dwójki:**

```cpp
std::has_single_bit(8u);       // true — 8 jest potęgą dwójki
std::has_single_bit(6u);       // false

std::bit_ceil(5u);             // 8 — najmniejsza potęga dwójki >= 5
std::bit_floor(5u);            // 4 — największa potęga dwójki <= 5
std::bit_width(5u);            // 3 — minimalna liczba bitów do reprezentacji 5
```

**Rotacje bitowe:**

```cpp
uint8_t b = 0b1010'0001u;

std::rotl(b, 1);   // 0b0100'0011 — rotacja w lewo o 1
std::rotr(b, 1);   // 0b1101'0000 — rotacja w prawo o 1 (uwaga: przykład poglądowy)
```

Wszystkie funkcje działają tylko dla typów całkowitych **bez znaku** i są `constexpr`.

##### Uzupełnienie (C++23): `std::byteswap` i `std::endian`

Różne procesory zapisują liczby wielobajtowe w innej kolejności bajtów (ang. _endianness_): **little-endian** (najmłodszy bajt pierwszy — x86, ARM) lub **big-endian** (najstarszy pierwszy — np. protokoły sieciowe). Kolejność bieżącej platformy sprawdza `std::endian` (C++20, nagłówek `<bit>`), a odwrócenie kolejności bajtów w liczbie całkowitej — `std::byteswap` (C++23):

```cpp
#include <bit>
#include <cstdint>

std::uint32_t liczba = 0x12345678;
std::uint32_t odwrocona = std::byteswap(liczba); // 0x78563412

if (std::endian::native == std::endian::little)
{
    // ta platforma jest little-endian
}
```

***

#### (C++20): Kalendarz i strefy czasowe (`<chrono>`)

C++20 znacząco rozszerza nagłówek `<chrono>` o obsługę kalendarza i stref czasowych. Przed C++20 `<chrono>` zawierał tylko typy czasu trwania (`duration`) i punkty w czasie (`time_point`), ale nie miał pojęcia o datach, godzinach ani strefach czasowych.

**Typy dat:**

```cpp
#include <chrono>
using namespace std::chrono;

// Konstruowanie dat
year_month_day dzisDzien = 2024y / January / 15;
year_month_day innyDzien = {year(2024), month(1), day(15)};

// Dostęp do składowych
dzisDzien.year();   // 2024
dzisDzien.month();  // January
dzisDzien.day();    // 15

// Sprawdzenie poprawności daty
dzisDzien.ok();     // true — data jest poprawna
(2024y / February / 30).ok(); // false — 30 lutego nie istnieje
```

**Arytmetyka na datach:**

```cpp
year_month_day data = 2024y / March / 1;

// Dodawanie miesięcy i lat
auto nastepnyMiesiac = data + months{1};  // 2024/April/1
auto nastepnyRok     = data + years{1};   // 2025/March/1
```

**Strefy czasowe:**

```cpp
// Bieżący czas w UTC
auto teraz = system_clock::now();

// Konwersja do strefy czasowej
auto* strefa = locate_zone("Europe/Warsaw");
auto lokalny = zoned_time{strefa, teraz};

std::cout << lokalny << "\n"; // wypisuje czas lokalny z offsetem
```

**Formatowanie dat:**

```cpp
// C++20 + std::format
auto data = 2024y / January / 15;
std::string s = std::format("{:%Y-%m-%d}", data); // "2024-01-15"
```

> **Nota:** obsługa stref czasowych wymaga dostępu do bazy danych stref (IANA Time Zone Database). Na Windows może wymagać dodatkowej konfiguracji.

***

#### (C++20/C++23): `std::ranges` i `std::format`

##### `std::ranges` (C++20)

C++20 wprowadza bibliotekę `<ranges>`, która dostarcza nowe podejście do algorytmów: zamiast par iteratorów (`begin`, `end`) operujemy na **zakresach** (_ranges_) — obiektach, które wiedzą, gdzie zaczyna się i kończy sekwencja.

Zakresy pozwalają na **leniwe komponowanie operacji** (_lazy composition_) bez tworzenia kontenerów pośrednich:

```cpp
#include <ranges>
#include <vector>
#include <iostream>

std::vector<int> v = {1, 2, 3, 4, 5, 6, 7, 8};

// Filtruj parzyste, pomnóż przez 2 — żadnych kopii, przetwarzanie leniwe
for (int x : v | std::views::filter([](int n){ return n % 2 == 0; })
               | std::views::transform([](int n){ return n * 2; }))
{
    std::cout << x << " "; // 4 8 12 16
}
```

C++23 rozszerza `std::ranges` o wiele nowych widoków i algorytmów (`std::views::zip`, `std::views::enumerate`, `std::ranges::to` i inne) — patrz sekcja „(C++23): nowe widoki i algorytmy zakresów” poniżej.

***

##### `std::format` (C++20)

C++20 wprowadza `<format>` — bezpieczną typowo alternatywę dla `printf` i wygodniejszą od budowania napisów przez `std::ostringstream`:

```cpp
#include <format>

std::string s = std::format("Witaj, {}! Masz {} lat.", "Ania", 30);
// s == "Witaj, Ania! Masz 30 lat."

std::string liczba = std::format("{:.2f}", 3.14159);
// liczba == "3.14"
```

Format jest sprawdzany **w czasie kompilacji** — błędna specyfikacja formatu to błąd kompilacji, a nie błąd wykonania.

##### (C++23): `std::print`, `std::println` i formatowanie zakresów

**`std::print` i `std::println`** (nagłówek `<print>`) wypisują sformatowany tekst bezpośrednio, bez pośredniego `std::string`. `println` dodaje na końcu znak nowej linii:

```cpp
#include <print>

std::println("Witaj, {}! Masz {} lat.", "Ania", 30);    // na standardowe wyjście
std::print(stderr, "Błąd: {}\n", "brak pliku");         // na dowolny strumień C (FILE*)
std::println(std::cerr, "Wartość: {}", 3.14);           // także na strumień C++ (wymaga <iostream>)
std::println();                                         // sama nowa linia
```

Zalety w porównaniu z `std::cout << std::format(...)`: krótszy zapis, mniejszy narzut oraz poprawne wypisywanie tekstu Unicode w terminalach (m.in. w systemie Windows).

**Formatowanie zakresów, krotek i par.** Kontenery, pary i krotki można teraz wypisać bez ręcznej pętli:

```cpp
std::vector<int> v = { 1, 2, 3 };
std::println("{}", v);                           // [1, 2, 3]
std::println("{}", std::make_pair(1, "a"));      // (1, "a")
std::println("{}", std::map<int, char>{ { 1, 'a' }, { 2, 'b' } }); // {1: 'a', 2: 'b'}
```

Wygląd wyniku zmienia się specyfikatorami:

* `{:n}` — bez nawiasów otaczających: `1, 2, 3`,
* `{::02x}` — specyfikator **elementów** po drugim dwukropku (tu: szesnastkowo, min. 2 cyfry): `[01, 0a]`,
* `{:?}` — format diagnostyczny: napis w cudzysłowie ze znakami specjalnymi zapisanymi jako sekwencje (`"a\tb"`).

Dodatkowo `std::format` potrafi wypisać `std::thread::id` i `std::stacktrace`.

**Własne funkcje opakowujące.** Typ `std::format_string<Argumenty...>` sprawdza napis formatu w czasie kompilacji (w C++23 dostępna jest też publiczna nazwa `std::basic_format_string`):

```cpp
template <typename... Argumenty>
void loguj(std::format_string<Argumenty...> format, Argumenty&&... argumenty)
{
    std::println("[LOG] {}", std::format(format, std::forward<Argumenty>(argumenty)...));
}

loguj("Wartość: {}", 42);       // OK
// loguj("Wartość: {}", 1, 2);  // błąd kompilacji: za dużo argumentów
```

**Pozostałe zmiany w `std::format` (C++23):**

* można formatować typy, których operacja formatowania nie jest `const` (np. niektóre widoki z `<ranges>`, jak wynik `std::views::filter`),
* szerokość pola (`{:10}`) jest liczona według szerokości znaków Unicode — znaki „szerokie” (np. chińskie) zajmują dwie kolumny,
* znakiem wypełnienia (`{:*^10}`) może być dowolny znak Unicode, także zapisywany w UTF-8 na wielu bajtach.

##### (C++26): `std::runtime_format`, `std::println()` i inne zmiany formatowania

* **Wzorce znane dopiero w czasie działania.** `std::format` sprawdza wzorzec już podczas kompilacji, więc nie przyjmie napisu wczytanego z pliku lub od użytkownika. C++26 daje do tego jawne narzędzie `std::runtime_format`:

```cpp
std::string wzorzec = wczytaj_wzorzec_z_pliku();                 // np. "Wartosc: {}"
std::string tekst = std::format(std::runtime_format(wzorzec), 42);
```

Poprzednio trzeba było użyć `std::vformat` i `std::make_format_args`. Błędny wzorzec zgłasza wyjątek `std::format_error` w czasie działania.

* **`std::println()` bez argumentów** wypisuje pustą linię (w C++23 trzeba było pisać `std::println("")`).
* **`std::formatter<std::filesystem::path>`** — ścieżki można wprost wypisywać przez `std::format` i `std::print`: `std::println("{}", sciezka);`.
* **`std::to_string` i `std::to_wstring` używają `std::format`.** Dla liczb całkowitych wynik się nie zmienia, ale dla liczb zmiennoprzecinkowych tak: `std::to_string(0.5)` zwraca teraz `"0.5"` (do C++23 — `"0.500000"`, bo wynik odpowiadał `printf("%f")`), a `std::to_string(1.0 / 3)` — najkrótszy zapis, który odtwarza liczbę. Kod, który polegał na sześciu miejscach po przecinku, trzeba poprawić (np. `std::format("{:.6f}", x)`).
* Wywołania `std::make_format_args` przyjmują tylko **lvalue** (tymczasowych wartości nie da się już przekazać — wcześniej prowadziło to do wiszących referencji).
* Dodano funkcje składowe `visit` do `std::basic_format_arg` (użyteczne w formatowaniu własnych typów).

***

#### (C++23): nowe widoki i algorytmy zakresów

C++20 dostarczył szkielet biblioteki `<ranges>` (patrz wyżej), ale zabrakło w nim wielu codziennych narzędzi. C++23 je uzupełnia. Wszystkie przykłady zakładają `#include <ranges>`, `<algorithm>` i `<vector>`.

##### Zamiana zakresu na kontener — `std::ranges::to`

W C++20 wynik potoku (widok) był leniwy i nie dało się go po prostu zapisać do kontenera — trzeba było pisać pętlę z `push_back`. `std::ranges::to` zamienia dowolny zakres na kontener:

```cpp
std::vector<int> v = { 1, 2, 3, 4, 5, 6 };

// Widok -> std::vector<int>
auto parzyste = v | std::views::filter([](int n) { return n % 2 == 0; })
                  | std::ranges::to<std::vector>();     // {2, 4, 6}
```

Kontenery można też tworzyć z zakresu bezpośrednio (znacznik `std::from_range`) i uzupełniać go metodami `append_range()`, `insert_range()` oraz `assign_range()`:

```cpp
std::vector<int> kopia(std::from_range, parzyste); // konstrukcja z zakresu
kopia.append_range(parzyste);                       // dopisanie zakresu na końcu
```

##### Łączenie i numerowanie elementów

* `std::views::zip(a, b, ...)` — łączy kilka zakresów w jeden; elementem jest krotka elementów (wiązania strukturalne działają),
* `std::views::enumerate` — dołącza do każdego elementu jego indeks,
* `std::views::cartesian_product(a, b)` — wszystkie pary (iloczyn kartezjański),
* `std::views::adjacent<N>` (i `pairwise` dla N = 2) — okno N sąsiednich elementów jako krotka.

```cpp
std::vector<int> liczby = { 1, 2, 3 };
std::vector<std::string> nazwy = { "a", "b", "c" };

for (auto [liczba, nazwa] : std::views::zip(liczby, nazwy))   // 1a 2b 3c
{
    std::cout << liczba << nazwa << ' ';
}

for (auto [indeks, wartosc] : liczby | std::views::enumerate) // 0:1 1:2 2:3
{
    std::cout << indeks << ':' << wartosc << ' ';
}

for (auto [a, b] : std::views::cartesian_product(std::vector{ 1, 2 }, std::vector{ 'x', 'y' })) // 1x 1y 2x 2y
{
    std::cout << a << b << ' ';
}
```

##### Dzielenie i łączenie zakresów

* `std::views::chunk(n)` — dzieli na kawałki po `n` elementów (ostatni może być krótszy),
* `std::views::slide(n)` — „przesuwane okno” długości `n`,
* `std::views::stride(n)` — co `n`-ty element,
* `std::views::chunk_by(warunek)` — dzieli tam, gdzie warunek dla sąsiednich elementów przestaje być prawdziwy,
* `std::views::join_with(separator)` — skleja zakresy, wstawiając separator,
* `std::views::repeat(wartość, n)` — `n` kopii wartości.

```cpp
std::vector<int> v = { 1, 2, 3, 4, 5 };

for (auto kawalek : v | std::views::chunk(2)) { /* {1,2}  {3,4}  {5} */ }
for (auto okno : v | std::views::slide(3))    { /* {1,2,3}  {2,3,4}  {3,4,5} */ }
for (int x : v | std::views::stride(2))       { /* 1  3  5 */ }

std::vector<std::string> slowa = { "a", "b", "c" };
auto polaczone = slowa | std::views::join_with(',') | std::ranges::to<std::string>(); // "a,b,c"
```

##### Nowe algorytmy

* `std::ranges::fold_left(zakres, wartośćPoczątkowa, operacja)` — „złożenie” zakresu (odpowiednik `std::accumulate`; są też `fold_right` oraz `fold_left_first` i `fold_right_last`, które nie wymagają wartości początkowej),
* `std::ranges::contains(zakres, wartość)` — czy zakres zawiera wartość (`contains_subrange` — czy zawiera podzakres),
* `std::ranges::find_last(zakres, wartość)` — ostatnie wystąpienie wartości (są też `find_last_if` i `find_last_if_not`),
* `std::ranges::starts_with` i `std::ranges::ends_with` — czy zakres zaczyna się (kończy) innym zakresem,
* `std::ranges::iota`, `std::ranges::shift_left` i `std::ranges::shift_right` — wersje znanych algorytmów działające na zakresach.

```cpp
std::vector<int> v = { 1, 2, 3, 4, 5 };

int suma = std::ranges::fold_left(v, 0, std::plus<>());   // 15
bool jest = std::ranges::contains(v, 3);                   // true
auto reszta = std::ranges::find_last(v, 3);                // podzakres od ostatniej trójki: {3, 4, 5}
```

##### Pozostałe zmiany

* `std::views::as_const` i `std::views::as_rvalue` — widok z elementami tylko do odczytu lub traktowanymi jak r-wartości (do przenoszenia),
* `std::ranges::owning_view` — widok, który **jest właścicielem** zakresu; dzięki temu potok można zastosować na obiekcie tymczasowym (np. `std::vector{1, 2, 3} | std::views::reverse`),
* `std::cbegin()` i pokrewne zawsze zwracają **stałe** iteratory, także dla widoków (np. `std::span`),
* `std::ranges::split_view` z C++20 został przemianowany na `lazy_split_view`, a `std::views::split` zwraca teraz nowy `split_view` (prostszy w użyciu, ale wymaga zakresu co najmniej jednokierunkowego),
* `std::const_iterator`, `std::basic_const_iterator` i `std::make_const_iterator` — iteratory tylko do odczytu (używa ich m.in. `std::views::as_const`),
* `std::ranges::range_adaptor_closure` — klasa bazowa (wzorzec CRTP) do pisania **własnych adapterów** używanych z operatorem `|`.

##### Poprawki mechanizmów z C++20

C++20 wprowadził `<ranges>` dość szybko, więc C++23 naprawia także kilka jego wad:

* widok nie musi już mieć konstruktora domyślnego (z konceptu `std::ranges::view` usunięto `default_initializable`) — widoki mogą więc przechowywać np. lambdy z przechwyceniami,
* adaptery zakresów działają z typami **tylko do przenoszenia** (ang. _move-only_),
* wiele widoków (m.in. `take_view` i `drop_view`) jest _borrowed_, gdy ich zakres bazowy jest _borrowed_ — algorytmy mogą wtedy zwrócić z nich iterator zamiast `std::ranges::dangling`,
* `views::join` działa także dla zakresów, których elementami są widoki zwracane przez wartość (np. wynik `views::transform`),
* `std::ranges::istream_view` został naprawiony; dodano `std::views::istream<T>`,
* iteratory spełniające koncepty z `<iterator>` (np. iteratory widoku `zip`) można przekazywać do klasycznych algorytmów (`std::sort`, `std::find` itd.), nawet jeśli nie spełniają dawnych wymagań dla iteratorów.

***

#### (C++23): `std::expected`

##### Problem: jak zwracać błędy?

C++03 i C++11 oferowały kilka sposobów zgłaszania błędów, a każdy z nich ma wady:

* **wyjątki** — dobre dla sytuacji naprawdę wyjątkowych, ale kosztowne, a z sygnatury funkcji nie widać, że coś może rzucić,
* **kody błędów** (np. zwracany `int` lub `errno`) — łatwo je zignorować, a wynik trzeba oddawać parametrem wyjściowym,
* **`std::optional`** (C++17) — informuje, że wyniku nie ma, ale nie mówi **dlaczego**.

C++23 dodaje `std::expected<T, E>` (nagłówek `<expected>`): obiekt, który zawiera **albo** oczekiwaną wartość typu `T`, **albo** błąd typu `E`. Błąd staje się częścią sygnatury funkcji i nie da się go przypadkiem pominąć.

##### Podstawy użycia

Wartość tworzymy zwykłym `return`, błąd — przez `std::unexpected`:

```cpp
#include <expected>
#include <string>

std::expected<double, std::string> podziel(double a, double b)
{
    if (b == 0.0)
    {
        return std::unexpected("dzielenie przez zero");  // błąd
    }

    return a / b;                                        // wartość
}

auto wynik = podziel(10, 4);

if (wynik)                          // czy zawiera wartość? (jak w std::optional)
{
    std::cout << *wynik << "\n";    // 2.5
}

auto blad = podziel(1, 0);

if (!blad)
{
    std::cout << blad.error() << "\n";   // dzielenie przez zero
}
```

Najważniejsze funkcje składowe:

* `has_value()` lub `operator bool` — czy jest wartość,
* `*w` i `w->` — dostęp do wartości (niezdefiniowane zachowanie, gdy jest błąd),
* `value()` — dostęp do wartości z kontrolą: rzuca `std::bad_expected_access<E>`, gdy jest błąd,
* `error()` — dostęp do błędu (niezdefiniowane zachowanie, gdy jest wartość),
* `value_or(x)` — wartość albo `x`, gdy jest błąd.

Dla funkcji, które nie zwracają wyniku, a mogą się nie powieść, służy `std::expected<void, E>`.

##### Operacje monadyczne

Tak jak w `std::optional` (patrz wyżej), można łączyć kroki w łańcuch; pierwszy błąd przerywa dalsze przetwarzanie:

* `and_then(f)` — dla wartości wywołuje `f(wartość)` (zwraca `expected`),
* `transform(f)` — dla wartości zamienia ją funkcją `f`,
* `or_else(f)` — dla błędu wywołuje `f(błąd)` (np. próba naprawy),
* `transform_error(f)` — zamienia typ lub treść błędu.

```cpp
#include <charconv>
#include <string_view>

std::expected<int, std::string> wczytajLiczbe(std::string_view tekst)
{
    int wartosc = 0;
    auto [wskaznik, kod] = std::from_chars(tekst.data(), tekst.data() + tekst.size(), wartosc);

    if (kod != std::errc() || wskaznik != tekst.data() + tekst.size())
    {
        return std::unexpected("to nie jest liczba: " + std::string(tekst));
    }

    return wartosc;
}

auto wynik = wczytajLiczbe("21")
    .transform([](int x) { return x * 2; })                                  // 42
    .and_then([](int x) -> std::expected<int, std::string>
    {
        if (x > 100)
        {
            return std::unexpected("wartość za duża");
        }
        return x;
    })
    .or_else([](const std::string& blad) -> std::expected<int, std::string>
    {
        std::cout << "błąd: " << blad << "\n";   // wykona się tylko przy błędzie
        return 0;                                // wartość zastępcza
    });
```

##### Kiedy używać?

* **`std::expected`** — błędy **spodziewane i częste** (wczytywanie danych, parsowanie, walidacja, operacje na plikach), gdy wywołujący ma zdecydować, co dalej,
* **`std::optional`** — gdy powód braku wyniku nie ma znaczenia (np. „nie znaleziono”),
* **wyjątki** — sytuacje naprawdę wyjątkowe i błędy, których nie da się sensownie obsłużyć lokalnie.

***

#### (C++23): `std::mdspan`

`std::span` (patrz wyżej) opisuje ciągły obszar pamięci jako **jednowymiarową** sekwencję. `std::mdspan` (nagłówek `<mdspan>`) robi to samo dla danych **wielowymiarowych**: jest niewłaścicielskim widokiem, który „układa” płaską pamięć w macierz, tablicę 3D itd.

Dotychczasowe rozwiązania miały wady: tablice `int[3][4]` mają rozmiar stały w czasie kompilacji, `std::vector<std::vector<int>>` rozprasza dane w pamięci, a ręczne indeksowanie `dane[w * kolumny + k]` łatwo pomylić.

```cpp
#include <iostream>
#include <mdspan>
#include <vector>

int main()
{
    // Jedna ciągła tablica sześciu liczb, oglądana jako macierz 2 wiersze × 3 kolumny.
    std::vector<int> dane = { 1, 2, 3,
                              4, 5, 6 };

    std::mdspan macierz(dane.data(), 2, 3); // wymiary podane w czasie działania; typy zostaną wydedukowane

    macierz[1, 2] = 60; // C++23: wielowymiarowy operator[] (wiersz 1, kolumna 2 -> dane[5])

    for (std::size_t w = 0; w < macierz.extent(0); ++w)       // extent(0) — liczba wierszy
    {
        for (std::size_t k = 0; k < macierz.extent(1); ++k)   // extent(1) — liczba kolumn
        {
            std::cout << macierz[w, k] << ' ';
        }
        std::cout << '\n';
    }
}
```

`std::mdspan<T, Wymiary, Układ, Akcesor>` ma cztery parametry szablonu:

* **wymiary** (ang. _extents_) — `std::dextents<std::size_t, 2>` (oba wymiary znane dopiero w czasie działania) lub `std::extents<std::size_t, 2, 3>` (wymiary stałe, znane w czasie kompilacji; można je mieszać),
* **układ** (ang. _layout_) — jak indeksy zamieniają się na adres: `std::layout_right` (domyślny, wierszami — jak w C i C++), `std::layout_left` (kolumnami — jak w Fortranie) i `std::layout_stride` (dowolne kroki),
* **akcesor** — sposób dostępu do elementów (rzadko zmieniany).

Dzięki parametryzacji jeden algorytm może pracować na danych z różnych bibliotek (np. obliczeniowych) bez kopiowania. C++26 dodaje `std::submdspan` — wycinanie podmacierzy (patrz niżej).

##### (C++26): `std::submdspan` i dalsze rozszerzenia `std::mdspan`

**Wycinanie fragmentów.** `std::submdspan` tworzy z `std::mdspan` **nowy widok** na wybrany fragment danych — bez kopiowania. Dla każdego wymiaru podaje się, co z niego wziąć:

* liczbę — jeden indeks (wymiar „znika” z wyniku),
* parę `{początek, koniec}` — zakres indeksów,
* `std::full_extent` — wszystko,
* `std::strided_slice{.offset = …, .extent = …, .stride = …}` — co drugi, co trzeci… element.

```cpp
#include <mdspan>
#include <numeric>
#include <vector>

int main()
{
    std::vector<int> dane(12);
    std::iota(dane.begin(), dane.end(), 0);        // 0, 1, 2, ... 11

    std::mdspan macierz(dane.data(), 3, 4);        // 3 wiersze, 4 kolumny

    // kolumna nr 1: wszystkie wiersze (full_extent), jedna kolumna (indeks 1) -> widok jednowymiarowy
    auto kolumna = std::submdspan(macierz, std::full_extent, 1);   // elementy: 1, 5, 9

    // blok: wiersze 0-1 i kolumny 1-2 (koniec zakresu jest wyłączony)
    auto blok = std::submdspan(macierz, std::pair{0, 2}, std::pair{1, 3});   // 2x2: 1 2 / 5 6

    kolumna[0] = 100;                              // zapis przez widok zmienia dane źródłowe: dane[1] == 100
}
```

**Inne dodatki do `<mdspan>`:**

* `std::dims<N>` — skrót dla `N` wymiarów określanych w czasie wykonania (`std::dims<2>` zamiast `std::dextents<std::size_t, 2>`),
* `std::layout_left_padded` i `std::layout_right_padded` — układy z dopełnieniem wierszy lub kolumn (np. do granicy wyrównania wektorowego),
* `std::aligned_accessor` — akcesor informujący kompilator, że dane są wyrównane do podanej liczby bajtów,

> **Dostępność:** GCC 16 (`-std=c++26`).

***

#### (C++23): kontenery płaskie (`std::flat_map`, `std::flat_set`)

Kontenery asocjacyjne `std::map` i `std::set` są zbudowane z drzew: każdy element leży w osobnym węźle w innym miejscu pamięci. Procesor źle radzi sobie z takim „skakaniem” po pamięci. C++23 dodaje **kontenery płaskie** (ang. _flat containers_), które trzymają elementy w **posortowanych, ciągłych tablicach** (domyślnie `std::vector`):

* `std::flat_map` i `std::flat_multimap` (nagłówek `<flat_map>`),
* `std::flat_set` i `std::flat_multiset` (nagłówek `<flat_set>`).

Interfejs jest taki jak w `std::map` i `std::set`:

```cpp
#include <flat_map>
#include <iostream>
#include <string>

int main()
{
    std::flat_map<std::string, int> wiek; // klucze i wartości w dwóch posortowanych wektorach

    wiek["Ala"] = 30;
    wiek["Jan"] = 25;
    wiek.insert({ "Ewa", 41 });

    for (const auto& [imie, lata] : wiek)  // iteracja w kolejności kluczy: Ala, Ewa, Jan
    {
        std::cout << imie << ": " << lata << '\n';
    }
}
```

Różnice w stosunku do drzew:

|                         | `std::map` / `std::set`                        | `std::flat_map` / `std::flat_set`                        |
| ----------------------- | ---------------------------------------------- | -------------------------------------------------------- |
| Wyszukiwanie i iteracja | wolniejsze (węzły w różnych miejscach pamięci) | szybsze (dane ciągłe, dobry użytek z pamięci podręcznej) |
| Zużycie pamięci         | duże (narzut na każdy węzeł)                   | małe                                                     |
| Wstawianie i usuwanie   | szybkie (`O(log n)`)                           | wolne (`O(n)` — trzeba przesunąć elementy)               |
| Iteratory i referencje  | stabilne po wstawieniu                         | **unieważniane** po wstawieniu i usunięciu               |

Dobrze nadają się do danych, które są często **czytane**, a rzadko zmieniane (słowniki, tablice konfiguracyjne). Jeśli dane są już posortowane i bez duplikatów, można je wstawić jednym krokiem, przekazując znacznik `std::sorted_unique`. Zamiast `std::vector` można podać inny kontener sekwencyjny (np. `std::deque`) jako parametr szablonu.

***

#### (C++23): ślad stosu (`std::stacktrace`)

Gdy program kończy się błędem, często najważniejsze pytanie brzmi: **jakie funkcje były wtedy wywołane?** C++23 dodaje nagłówek `<stacktrace>`, który pozwala zapisać **ślad stosu** (ang. _stack trace_) — listę funkcji, które doprowadziły do bieżącego miejsca:

```cpp
#include <iostream>
#include <stacktrace>

void zglosBlad()
{
    // Zapisuje bieżący stos wywołań (od tej funkcji w głąb).
    std::stacktrace slad = std::stacktrace::current();

    for (const auto& wpis : slad)   // każdy wpis to jedna ramka stosu
    {
        std::cout << wpis.description()                 // nazwa funkcji
                  << " (" << wpis.source_file()         // plik źródłowy
                  << ":" << wpis.source_line() << ")\n"; // numer linii
    }

    // Albo od razu cały ślad:
    // std::cout << slad << '\n';
}
```

Uwagi praktyczne:

* nazwy plików i numery linii są dostępne tylko, gdy program skompilowano z **informacjami debugowymi** (np. `-g`),
* niektóre implementacje wymagają dodatkowej biblioteki przy linkowaniu (w GCC: `-lstdc++exp`, w starszych wersjach `-lstdc++_libbacktrace`),
* zapisanie śladu kosztuje, więc nie robi się tego w gorących pętlach; typowe zastosowanie to logowanie błędów i zgłaszanie wyjątków,
* `std::stacktrace` można wypisać strumieniem lub przez `std::format`; istnieje też `std::pmr::stacktrace` z własnym alokatorem.

***

#### (C++23): drobne rozszerzenia biblioteki

##### `std::invoke_r`

`std::invoke` (C++17) wywołuje dowolny obiekt wywoływalny. `std::invoke_r<R>` robi to samo, ale **konwertuje wynik** do wskazanego typu `R`:

```cpp
double wynik = std::invoke_r<double>([](int a, int b) { return a + b; }, 1, 2); // int 3 -> double 3.0
```

##### Więcej funkcji `constexpr`

C++23 dodaje `constexpr` do kolejnych elementów biblioteki: `std::optional` i `std::variant` (w tym operacji monadycznych), `std::unique_ptr`, `std::bitset`, całkowitoliczbowych `std::to_chars` i `std::from_chars`, porównania `std::type_info` oraz części funkcji z `<cmath>` i `<cstdlib>` (tych, które nie ustawiają `errno`, np. `std::abs`, `std::floor`, `std::fmod`).

```cpp
constexpr int funkcja()
{
    auto wskaznik = std::make_unique<int>(42); // C++23: unique_ptr w funkcji constexpr
    return *wskaznik;
}

static_assert(funkcja() == 42);
```

##### `<spanstream>` — strumienie na gotowym buforze

`std::ispanstream`, `std::ospanstream` i `std::spanstream` to strumienie tekstowe, które czytają z gotowego bufora i zapisują do niego (przekazanego jako `std::span`) — **bez alokacji pamięci i bez kopiowania**, w przeciwieństwie do `std::stringstream`:

```cpp
#include <spanstream>

char bufor[64];
std::ospanstream wyjscie{ std::span<char>{ bufor } };

wyjscie << "wartosc: " << 42;

auto zapisane = wyjscie.span();   // std::span<char> obejmujący zapisany tekst: "wartosc: 42"
```

##### Tryb wyłączny dla plików

Do trybów otwarcia plików dodano flagę `std::ios::noreplace` (odpowiednik flagi `"x"` z języka C): otwarcie się **nie powiedzie**, jeśli plik już istnieje. Chroni to przed przypadkowym nadpisaniem:

```cpp
std::ofstream plik("dane.txt", std::ios::out | std::ios::noreplace);

if (!plik.is_open())
{
    // plik już istnieje (lub nie dało się go utworzyć)
}
```

##### Pozostałe zmiany (w skrócie)

* `std::stack` i `std::queue` można konstruować z pary iteratorów,
* `std::span` i `std::string_view` są **trywialnie kopiowalne**,
* `std::exchange` ma warunkowe `noexcept`,
* `std::barrier` ma doprecyzowane gwarancje dotyczące wykonania kroku kończącego fazę,
* koncepty porównań (`std::equality_comparable_with` i pokrewne) obsługują typy tylko do przenoszenia (ang. _move-only_),
* użytkownik nie może specjalizować `std::allocator_traits`,
* `std::reference_wrapper` ma specjalizację `std::basic_common_reference`, więc `std::common_reference_t` z jego udziałem może być referencją,
* dla `std::pmr` dodano aliasy `std::pmr::stacktrace` i `std::pmr::generator` (z alokatorem polimorficznym).

#### (C++26): nowe widoki i algorytmy zakresów

C++26 uzupełnia zakresy (ang. _ranges_) o kilka widoków i funkcji, których wyraźnie brakowało po C++20 i C++23.

##### `std::views::concat` — sklejanie zakresów

Do C++23 połączenie kilku **różnych** kontenerów w jedną sekwencję wymagało kopiowania albo sztuczek z `views::join` (który potrzebuje zakresu zakresów). `std::views::concat` (ang. _concatenate_ — połącz) skleja dowolne zakresy ze sobą bez kopiowania i bez alokacji:

```cpp
#include <array>
#include <iostream>
#include <ranges>
#include <vector>

int main()
{
    std::vector<int> wektor = {1, 2};
    std::array<int, 2> tablica = {3, 4};
    int surowa[] = {5, 6};                       // zwykła tablica też się nadaje

    // Jeden widok obejmujący wszystkie trzy zakresy; elementy nie są kopiowane
    for (int x : std::views::concat(wektor, tablica, surowa))
    {
        std::cout << x << " ";                   // wypisze: 1 2 3 4 5 6
    }
    std::cout << "\n";
}
```

Wynik jest zapisywalny, jeśli zapisywalne są wszystkie składniki (można przez widok zmieniać elementy), a dostęp swobodny (`[i]`) działa, jeśli wszystkie zakresy go obsługują. Elementy zakresów muszą mieć wspólny typ (np. `int` i `int&`); zakresy `int` i `std::string` nie dadzą się skleić.

##### `std::views::indices` — indeksy od zera

Pętla po indeksach wymagała zapisu `std::views::iota(0, n)`, w którym typ `0` (`int`) i typ `n` (zwykle `std::size_t`) się różnią — co daje ostrzeżenia lub błędy. `std::views::indices(n)` tworzy sekwencję `0, 1, …, n-1` w typie samego `n`:

```cpp
std::vector<std::string> imiona = {"Ala", "Ola", "Ela"};

for (auto i : std::views::indices(imiona.size()))      // i ma typ std::size_t; bez ostrzeżeń o znaku
{
    std::cout << i << ": " << imiona[i] << "\n";
}
```

##### `std::views::cache_latest` — zapamiętanie ostatniego elementu

Typowy problem: widok `transform` oblicza wartość **przy każdym** odczycie elementu, a następujący po nim `filter` czyta element dwa razy (raz do sprawdzenia, raz do przekazania dalej) — więc kosztowna funkcja wykonuje się podwójnie:

```cpp
auto kosztowna = [](int x) { return x * x; };            // wyobraźmy sobie, że działa długo

auto wynik = liczby
           | std::views::transform(kosztowna)
           | std::views::cache_latest                     // zapamiętuje ostatni wynik: transform liczy raz na element
           | std::views::filter([](int x) { return x % 2 == 0; });
```

Cena: widok jest tylko zakresem wejściowym (jednokrotny odczyt, brak wstecznego iterowania).

##### `std::views::to_input` i `std::ranges::reserve_hint`

* `std::views::to_input` — obniża kategorię iteratorów do wejściowych. Przydaje się do testów algorytmów oraz do wyłączania optymalizacji zależnych od kategorii iteratora.
* `std::ranges::reserve_hint(r)` oraz pojęcie `std::ranges::approximately_sized_range` — zakres może podać **szacowany** rozmiar, nawet jeśli dokładnego nie zna (np. `filter` zna górną granicę). Korzysta z tego m.in. `std::ranges::to`, żeby zarezerwować pamięć kontenera.

##### `std::ranges::generate_random` — losowe wypełnienie zakresu

Wypełnienie zakresu liczbami losowymi wymagało dotąd pętli albo `std::generate` z lambdą:

```cpp
#include <random>

std::vector<int> dane(10);
std::mt19937 generator{std::random_device{}()};
std::uniform_int_distribution<int> rozklad{1, 6};          // rzut kostką

std::ranges::generate_random(dane, generator, rozklad);     // C++26: każdy element z rozkładu
```

Można też podać sam generator (bez rozkładu) — elementy otrzymają wartości wprost z generatora.

> **Dostępność:** `concat`, `indices`, `cache_latest`, `to_input` i `generate_random` — GCC 16 w trybie `-std=c++26`.

***

#### (C++26): `std::inplace_vector` — wektor o stałej pojemności

`std::vector` zawsze alokuje pamięć na stercie — to bywa niedopuszczalne w systemach wbudowanych, w kodzie czasu rzeczywistego (brak nieprzewidywalnych opóźnień) albo tam, gdzie alokacja jest po prostu zakazana. `std::array<T, N>` nie alokuje, ale zawsze ma **dokładnie** `N` elementów. `std::inplace_vector<T, N>` (nagłówek `<inplace_vector>`) łączy te zalety: ma interfejs wektora (`push_back`, `size`, `insert`, `erase`…), lecz elementy leżą **wewnątrz samego obiektu** (jak w tablicy), a pojemność jest stała i wynosi `N`:

```cpp
#include <inplace_vector>

std::inplace_vector<int, 4> v = {0, 1, 2};   // pojemność 4, rozmiar 3; nie ma żadnej alokacji
v.push_back(3);                              // rozmiar 4 — wektor jest pełny
```

##### Co się dzieje po przekroczeniu pojemności?

Wektor nie może urosnąć, więc tradycyjne `push_back` na pełnym obiekcie **zgłasza wyjątek** `std::bad_alloc`. Ponieważ wyjątki bywają wyłączone w systemach wbudowanych, są też warianty bez wyjątków:

```cpp
if (int* wskaznik = v.try_push_back(13); wskaznik == nullptr)   // pełny: zwraca nullptr zamiast zgłaszać wyjątek
{
    std::cout << "Brak miejsca\n";
}

v.pop_back();
v.unchecked_push_back(7);   // bez sprawdzania: jeśli nie ma miejsca, zachowanie niezdefiniowane — tylko gdy to pewne
```

Pozostałe funkcje „try\_” to `try_emplace_back` i `try_append_range`.

##### Zastosowania i własności

* elementy leżą ciągle w pamięci (tak jak w `std::vector` i `std::array`), więc `data()` można przekazać do funkcji z C,
* obiekt jest trywialnie kopiowalny, jeśli `T` taki jest (można go kopiować `memcpy`),
* klasa działa w `constexpr` — także dla typów nietrywialnych (C++26),
* rozmiar obiektu to w przybliżeniu `N * sizeof(T)`, więc duże `N` na stosie grozi jego przepełnieniem.

Zasada wyboru: znasz górną granicę liczby elementów i nie chcesz alokacji — `inplace_vector`; liczba elementów ustalona na stałe — `std::array`; nieznana — `std::vector`.

> **Dostępność:** GCC 16 (`-std=c++26`); w libc++ trwają prace.

***

#### (C++26): `std::hive` — kontener ze stabilnymi wskaźnikami

**Problem.** `std::vector` po usunięciu elementu z środka przesuwa kolejne, a wskaźniki i iteratory do nich przestają być poprawne; po dodaniu elementów może przenieść całą zawartość w inne miejsce. `std::list` zachowuje poprawność wskaźników, ale jest wolna (każdy element w osobnej alokacji, rozrzucony po pamięci). Programy, które mają tysiące obiektów (cząsteczki, jednostki w grze, połączenia sieciowe) i często je dodają oraz usuwają, a jednocześnie trzymają do nich wskaźniki, potrzebują czegoś pośredniego.

`std::hive` (nagłówek `<hive>`, pochodzi z biblioteki `plf::colony`) przechowuje elementy w kilku osobno alokowanych **blokach**. Dzięki temu dodanie elementu nie przenosi istniejących, a usunięty element zostawia po sobie „dziurę”, którą iteracja pomija, a kolejne wstawienie **ponownie wykorzystuje**:

```cpp
#include <hive>
#include <iostream>

int main()
{
    std::hive<int> h;
    auto it1 = h.insert(10);          // insert zwraca iterator do nowego elementu
    auto it2 = h.insert(20);
    auto it3 = h.insert(30);

    int* wskaznik = &*it3;            // zapamiętujemy wskaźnik do elementu

    h.erase(it2);                     // usuwamy 20 — it1, it3 i wskaznik pozostają poprawne

    for (int x : h)                   // iteracja pomija usunięty element
    {
        std::cout << x << " ";        // wypisze 10 i 30 (kolejność nie jest gwarantowana)
    }
    std::cout << "\n" << *wskaznik << "\n";   // 30
}
```

##### Najważniejsze cechy

* **brak gwarantowanej kolejności** — nie ma `push_back` ani `operator[]`; o miejscu wstawienia decyduje implementacja (zwykle w pierwszą wolną „dziurę”),
* wstawianie i usuwanie w czasie stałym (zamortyzowanym); iteratory są dwukierunkowe,
* `get_iterator(wskaznik)` zamienia wskaźnik z powrotem na iterator,
* `splice(inny_hive)` przenosi bloki między obiektami w czasie stałym,
* `sort()` i `unique()` działają na elementach „w miejscu”,
* rozmiary bloków można ograniczyć: `std::hive<int> h(std::hive_limits(64, 4096));`, a zmienić później przez `reshape`.

`std::hive` **nie jest szybszym `std::vector`** — jest dobrym wyborem dopiero wtedy, gdy kolejność jest nieistotna, usuwania/dodawania jest dużo, a poprawność wskaźników do elementów jest wymagana.

> **Dostępność:** na dzień pisania żadna z głównych bibliotek standardowych nie wydała jeszcze `std::hive` (implementacja w libstdc++ jest w recenzji); referencyjna biblioteka to `plf::hive`.

***

#### (C++26): `<simd>` — równoległe operacje na wielu liczbach naraz (SIMD)

**SIMD** (ang. _Single Instruction, Multiple Data_ — jedna instrukcja, wiele danych) to rozkazy procesora, które w jednym kroku wykonują to samo działanie na kilku liczbach (np. dodają osiem liczb `float` naraz). Dają duże przyspieszenie w obliczeniach numerycznych, przetwarzaniu obrazów i dźwięku, ale zapis ich „ręcznie” wymaga rozszerzeń specyficznych dla procesora (SSE, AVX, NEON). Kompilator potrafi czasem zrobić to sam („autowektoryzacja”), lecz nie gwarantuje wyniku.

C++26 daje przenośny, jawny zapis w nagłówku `<simd>` (przestrzeń nazw `std::simd`). Podstawowy typ to `std::simd::vec<T, N>` — „wektor” `N` liczb typu `T`, który zachowuje się jak zwykła liczba: działają na nim zwykłe operatory, a każda operacja jest wykonywana na wszystkich elementach naraz. Gdy pominie się `N`, kompilator wybiera szerokość odpowiednią dla procesora:

```cpp
#include <simd>
#include <iostream>

int main()
{
    namespace sd = std::simd;                               // skrót przestrzeni nazw

    using wektor = sd::vec<float>;                          // tyle liczb float, ile mieści jeden rejestr procesora

    wektor a = 2.0f;                                        // wszystkie elementy równe 2
    wektor b([](auto i) { return static_cast<float>(i); }); // element nr i ma wartość i: 0, 1, 2, ...

    wektor c = a * b + 1.0f;                                // jedno wyrażenie, wiele liczb naraz

    std::cout << "Szerokość: " << wektor::size() << "\n";
    std::cout << "Suma elementów: " << sd::reduce(c) << "\n";
}
```

##### Wczytywanie i zapisywanie danych

Dane z tablic lub wektorów wczytuje się funkcjami `unchecked_load` (zakłada, że jest dość elementów) i `partial_load` (bezpiecznie obsługuje końcówkę):

```cpp
float suma_kwadratow(const std::vector<float>& dane)
{
    namespace sd = std::simd;
    using wektor = sd::vec<float>;

    float suma = 0.0f;
    for (std::size_t i = 0; i < dane.size(); i += wektor::size())
    {
        // wczytuje do wektor::size() elementów; gdy zostało mniej, resztę uzupełnia zerami
        wektor w = sd::partial_load<wektor>(dane.data() + i, dane.size() - i);
        suma += sd::reduce(w * w);                          // reduce dodaje wszystkie elementy wektora
    }
    return suma;
}
```

Analogiczne funkcje zapisujące to `unchecked_store` i `partial_store`.

##### Warunki i maski

Porównanie dwóch wektorów daje **maskę** (`std::simd::mask<T, N>`) — po jednym `bool` na element. Maska służy do wyboru wartości element po elemencie, zastępując rozgałęzienia `if`, które w SIMD nie istnieją:

```cpp
wektor x = /* ... */;
wektor wartosc_bezwzgledna = sd::select(x < 0.0f, -x, x);   // dla ujemnych -x, dla pozostałych x
```

Typ `std::simd::vec` obsługuje także funkcje matematyczne z `<cmath>` (`sqrt`, `sin`…), `min`, `max`, `clamp` oraz redukcje (`reduce`, `reduce_min`, `reduce_max`).

> **Dostępność:** GCC 16. Przykłady opisują interfejs z finalnego standardu; starsze wersje roboczej specyfikacji używały nazw `std::basic_simd`/`std::simd` (jeśli spotkasz je w materiałach z lat 2023–2024, odpowiadają one `std::simd::basic_vec`/`std::simd::vec`).

***

#### (C++26): `<linalg>` — algebra liniowa na `std::mdspan`

Mnożenie macierzy, iloczyny skalarne czy rozwiązywanie układów równań to podstawa obliczeń naukowych. Ich szybkie implementacje istnieją od dziesięcioleci w bibliotece **BLAS** (ang. _Basic Linear Algebra Subprograms_), w C++ jednak trzeba było je wywoływać przez interfejs C (z wskaźnikami, krokami i oznaczeniami typu `'N'`/`'T'`). Nagłówek `<linalg>` (przestrzeń nazw `std::linalg`) udostępnia **ten sam zakres funkcji w postaci C++**, operujących na `std::mdspan` (opisanym wyżej w C++23):

```cpp
#include <linalg>
#include <mdspan>
#include <vector>

int main()
{
    // macierze 2x2 przechowywane w zwykłych wektorach; mdspan nadaje im kształt
    std::vector<double> a_dane = {1, 2,
                                  3, 4};
    std::vector<double> b_dane = {5, 6,
                                  7, 8};
    std::vector<double> c_dane(4);

    std::mdspan a(a_dane.data(), 2, 2);
    std::mdspan b(b_dane.data(), 2, 2);
    std::mdspan c(c_dane.data(), 2, 2);

    std::linalg::matrix_product(a, b, c);      // c = a * b  (mnożenie macierzy)
    // c_dane zawiera teraz: 19 22 43 50

    std::linalg::scale(2.0, c);                // każdy element macierzy c razy 2
}
```

Funkcje są pogrupowane jak w BLAS: operacje na wektorach (np. `scale`, `copy`, `add`, `dot`, normy), macierz–wektor (`matrix_vector_product`, rozwiązywanie układów z macierzą trójkątną) i macierz–macierz (`matrix_product`, aktualizacje rzędu k). Widoki bez kopiowania danych dają `std::linalg::transposed`, `scaled` i `conjugated`.

Każda funkcja ma wariant z **polityką wykonania** (`std::execution::par`, `par_unseq` — patrz „Równoległe algorytmy STL”) jako pierwszym argumentem; implementacja może wtedy skorzystać z wielu wątków. Biblioteka standardowa może też wywołać zoptymalizowany BLAS zainstalowany w systemie.

> **Dostępność:** implementacja referencyjna to biblioteka `kokkos/stdBLAS`; wbudowane w biblioteki standardowe dopiero się pojawiają.

***

#### (C++26): utwardzona biblioteka standardowa (hardening)

Większość groźnych błędów w C++ to naruszenie warunku wstępnego biblioteki: `v[10]` w wektorze o pięciu elementach, `front()` na pustym kontenerze, `*opt` na pustym `std::optional`. Zgodnie ze standardem to **niezdefiniowane zachowanie** — program może działać „dobrze”, zepsuć dane albo zostać wykorzystany do ataku. Sprawdzanie takich warunków kosztuje niewiele, więc kompilatory od dawna oferowały tryby diagnostyczne, jednak każdy po swojemu (np. `_GLIBCXX_ASSERTIONS` w libstdc++, `_LIBCPP_HARDENING_MODE` w libc++).

C++26 **włącza to do standardu**. Biblioteka standardowa deklaruje, że niektóre warunki wstępne są „utwardzone” (ang. _hardened_): ich naruszenie nie jest już niezdefiniowanym zachowaniem, lecz **naruszeniem kontraktu** (patrz sekcja „Kontrakty”) obsługiwanym w trybie innym niż `ignore` — w praktyce program zostaje przerwany, zanim dojdzie do uszkodzenia pamięci. Dotyczy to wyłącznie warunków związanych z bezpieczeństwem pamięci, m.in.:

* `operator[]` w `std::vector`, `std::array`, `std::deque`, `std::string`, `std::string_view`, `std::span`, `std::mdspan`, `std::bitset` i `std::valarray`,
* `front()`, `back()`, `pop_back()`, `pop_front()` na pustych kontenerach,
* `operator*` i `operator->` obiektu `std::optional` oraz dostęp do wartości lub błędu w `std::expected`,
* `first`, `last`, `subspan` w `std::span`.

```cpp
std::vector<int> v = {1, 2, 3};
int x = v[5];     // C++23: UB; w bibliotece utwardzonej C++26: naruszenie kontraktu (program zostaje przerwany)
```

Standard **nie określa, jak włączyć** tryb utwardzony — to zależy od implementacji (np. `-fhardened`, `-D_GLIBCXX_ASSERTIONS`, `-D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_FAST`), a stan implementacji można sprawdzić makrami z rodziny `__cpp_lib_hardened_…` (np. `__cpp_lib_hardened_vector`). Koszt jest niewielki: Google podało średnio 0,3% spowolnienia w całej swojej bazie kodu, przy ponad tysiącu wykrytych błędów.

Zalecenie: w nowych projektach włączaj tryb utwardzony przynajmniej w wersjach testowych i w kodzie przetwarzającym dane z zewnątrz.

#### (C++26): drobne rozszerzenia biblioteki

Poniżej mniejsze dodatki do biblioteki standardowej C++26, które nie wymagały osobnych sekcji.

##### `std::constant_wrapper` — stałe zachowane w typie

Parametr `constexpr` funkcji jest wewnątrz niej zwykłą zmienną — kompilator „zapomina”, że wartość była stałą, więc nie da się jej użyć np. jako rozmiaru tablicy. Już C++11 miał `std::integral_constant`, który przenosi wartość w typie, ale był niewygodny: działania na nim dawały zwykłe liczby. `std::constant_wrapper<V>` (nagłówek `<utility>`), z krótkim zapisem `std::cw<V>`, pamiętają stałą w typie, a **wynik każdego działania też jest stałą** zapisaną w typie:

```cpp
#include <type_traits>
#include <utility>

constexpr auto a = std::cw<40>;                    // wartość 40 zapisana w typie
constexpr auto b = std::cw<2>;

constexpr auto suma = a + b;                       // wynik to też stała: typ std::constant_wrapper<42>
static_assert(std::is_same_v<std::remove_const_t<decltype(suma)>, std::constant_wrapper<42>>);

int tablica[suma];                                 // suma zamienia się na int, więc można jej użyć jako rozmiaru
```

Obiekt `constant_wrapper` zamienia się niejawnie na swoją wartość, a operatory (łącznie z wywołaniem funkcji i `[]`) działają, jeśli działa operacja na wartości. Wykorzystują go inne elementy C++26, m.in. `std::function_ref` (przekazanie funkcji znanej w czasie kompilacji) oraz wycinanie fragmentów w `std::submdspan`.

##### `std::text_encoding` — kodowanie znaków

Nagłówek `<text_encoding>` pozwala **zapytać, jakiego kodowania znaków używa program** — bez zgadywania z ustawień regionalnych i bez funkcji systemowych:

```cpp
#include <iostream>
#include <text_encoding>

int main()
{
    // kodowanie literałów napisowych ustalone w czasie kompilacji (zwykle UTF-8)
    constexpr std::text_encoding literalne = std::text_encoding::literal();

    // kodowanie środowiska uruchomieniowego (np. terminala), sprawdzane w czasie działania
    std::text_encoding srodowisko = std::text_encoding::environment();

    std::cout << "Literaly: " << literalne.name() << "\n";
    std::cout << "Srodowisko: " << srodowisko.name() << "\n";

    if (srodowisko == std::text_encoding::UTF8)       // porównanie ze znanym kodowaniem
    {
        std::cout << "Terminal obsluguje UTF-8\n";
    }
}
```

Obiekt zawiera nazwę, numer z rejestru IANA (`mib()`) i listę nazw alternatywnych (`aliases()`); jest trywialnie kopiowalny.

##### Arytmetyka nasycona (saturation arithmetic)

Zwykłe dodawanie liczb całkowitych z przepełnieniem jest dla typów ze znakiem **niezdefiniowanym zachowaniem**, a dla bez znaku „zawija się” od zera. Czasem potrzebne jest trzecie zachowanie: wynik **zatrzymuje się na granicy typu** (jak jasność piksela, która nie może przekroczyć 255). Nagłówek `<numeric>` dostarcza funkcje `add_sat`, `sub_sat`, `mul_sat` i `div_sat` oraz `saturate_cast`:

```cpp
#include <numeric>

unsigned char jasnosc = std::add_sat<unsigned char>(200, 100);   // 255 (a nie 44, jak przy zawijaniu)

signed char maly = std::saturate_cast<signed char>(1000);         // 127 — wartość przycięta do zakresu typu
```

##### `std::is_within_lifetime` i nowe cechy typów

* `std::is_within_lifetime(wskaznik)` (nagłówek `<type_traits>`) — odpowiada na pytanie: **czy obiekt, na który wskazuje wskaźnik, jest teraz żywy**? Działa tylko w czasie kompilacji i pozwala sprawdzić, która składowa **unii** jest aktywna — co w `constexpr` było wcześniej niemożliwe:

```cpp
union Wartosc
{
    int calkowita;
    float rzeczywista;
};

constexpr bool czy_calkowita(const Wartosc& w)
{
    return std::is_within_lifetime(&w.calkowita);   // true, jeśli aktywną składową jest "calkowita"
}

constexpr Wartosc w{.calkowita = 5};
static_assert(czy_calkowita(w));
```

* `std::is_virtual_base_of_v<Baza, Pochodna>` — czy `Baza` jest **wirtualną** klasą bazową `Pochodna`,
* `std::is_sufficiently_aligned<N>(wskaznik)` — czy wskaźnik jest wyrównany do `N` bajtów (przydatne przy SIMD i `aligned_accessor`).

##### Napisy: współpraca z `std::string_view`

W C++17 dodano `std::string_view`, ale część standardowych klas nadal go nie rozumiała i wymagała zbędnego tworzenia tymczasowego `std::string`. C++26 uzupełnia luki:

```cpp
std::string imie = "ala";
std::string_view dopisek = " ma kota";

std::string razem = imie + dopisek;                 // łączenie std::string i std::string_view (wcześniej błąd)

std::istringstream strumien{dopisek};               // strumień budowany z std::string_view
std::bitset<8> bity{std::string_view{"1010"}};      // bitset z std::string_view
```

##### Debugowanie: `<debugging>` i ulepszone `assert`

Nagłówek `<debugging>` zawiera trzy funkcje przenośnej współpracy z debuggerem (dotąd każdy system miał własne: `__debugbreak`, `raise(SIGTRAP)` itd.):

* `std::is_debugger_present()` — czy program jest uruchomiony pod debuggerem,
* `std::breakpoint()` — zatrzymuje program tak, jakby ustawiono w tym miejscu punkt przerwania,
* `std::breakpoint_if_debugging()` — zatrzymuje tylko wtedy, gdy debugger jest podłączony:

```cpp
#include <debugging>

void obsluz_blad()
{
    std::breakpoint_if_debugging();   // pod debuggerem: stop; bez debuggera: nic się nie dzieje
}
```

Makro `assert` (z `<cassert>`) przyjmuje teraz dowolną liczbę argumentów, więc przecinki wewnątrz klamer nie psują już wywołania:

```cpp
assert(wektor == std::vector<int>{1, 2, 3});   // C++26: poprawne; wcześniej makro widziało "za dużo argumentów"
```

##### Więcej `constexpr` w bibliotece

Lista funkcji i klas, które można używać w obliczeniach w czasie kompilacji, jest dłuższa:

* kolejne kontenery i adaptery kontenerów (`std::map`, `std::set`, `std::deque`, `std::list`, `std::queue`, `std::stack`, `std::priority_queue` i pokrewne),
* stabilne sortowanie (`std::stable_sort`, `std::stable_partition`, `std::inplace_merge`),
* `std::atomic` i `std::atomic_ref`,
* algorytmy na niezainicjowanej pamięci (`std::uninitialized_copy`, `std::uninitialized_fill` itd.),
* klasy wyjątków (`std::exception`, `std::bad_alloc`…) — razem z możliwością rzucania i łapania wyjątków w `constexpr` (patrz sekcja o `constexpr`),
* `std::inplace_vector`.

```cpp
constexpr int suma_kluczy()
{
    std::map<int, std::string> mapa = {{1, "a"}, {2, "b"}};   // mapa w czasie kompilacji
    int suma = 0;
    for (const auto& [klucz, wartosc] : mapa)
    {
        suma += klucz;
    }
    return suma;
}

static_assert(suma_kluczy() == 3);
```

##### Biblioteka wolnostojąca (freestanding)

**Implementacja wolnostojąca** to taka, która działa bez systemu operacyjnego (mikrokontrolery, jądra systemów) i dostarcza tylko część biblioteki standardowej. C++26 znacznie poszerza ten podzbiór: dochodzą m.in. fragmenty `<algorithm>`, `<numeric>`, `<random>`, `<memory>`, klasy `std::span`, `std::expected`, `std::optional`, część `<charconv>`, `<cstring>`, `<cwchar>`, `std::char_traits` i `std::errc`, a operator `::operator new` staje się opcjonalny. Funkcja `std::strtok` została z tego podzbioru usunięta. Dla kodu wbudowanego oznacza to, że więcej standardowych narzędzi działa bez bibliotek zewnętrznych.

##### Drobne dodatki

* `std::span::at(indeks)` — dostęp z kontrolą zakresu (jak `vector::at`; zgłasza `std::out_of_range`); `std::span` można też tworzyć z listy inicjalizacyjnej,
* `std::weak_ptr` jako klucz w kontenerach nieuporządkowanych — dzięki funkcjom `std::owner_hash` i `std::owner_equal`,
* `std::complex` obsługuje protokół krotek: `auto [re, im] = liczba;` oraz `std::get<0>(liczba)`,
* `std::variant::visit` i `std::basic_format_arg::visit` jako **funkcje składowe**: `wariant.visit(funkcja)`,
* `std::monostate` jest w nagłówku `<utility>` (a nie tylko w `<variant>`),
* algorytmy przyjmują listę klamrową jako wartość: `std::ranges::find(wektor_par, {1, 2})`,
* `std::bind_front<&funkcja>(…)`, `std::bind_back<…>` i `std::not_fn<…>` przyjmują wywoływalny obiekt także jako parametr szablonu (bez przechowywania wskaźnika),
* `std::atomic_ref::address()` — adres obiektu, na który wskazuje `atomic_ref`,
* uchwyty natywne (`native_handle()`) w strumieniach plikowych, analogicznie jak w `std::thread` (np. deskryptor pliku w POSIX),
* nowe przedrostki SI w `std::ratio`: `quecto`, `ronto`, `ronna`, `quetta`,
* funkcje skrótu (`std::hash`) dla typów z `<chrono>` (np. `std::chrono::seconds`, `time_point`),
* porównania `std::reference_wrapper` i poprawione ograniczenia porównań `std::pair`, `std::tuple`, `std::optional`, `std::variant`.

***

### Mechanizmy wielowątkowe (threading facilities)

C++03 nie miał **żadnego** wbudowanego wsparcia dla wielowątkowości w standardzie języka. Programiści musieli korzystać z bibliotek zależnych od platformy: `pthreads` na systemach POSIX (Linux, macOS) lub `WinAPI` na Windows. Kod wielowątkowy pisany w C++03 był nieprzenośny i trudny w utrzymaniu.

C++11 zmienia to fundamentalnie — wprowadza model pamięci dla wielu wątków oraz kompletną bibliotekę do programowania wielowątkowego, przenośną między platformami.

#### Podstawowe pojęcia

##### Czym jest wątek?

Program uruchomiony na komputerze wykonuje instrukcje **sekwencyjnie** — jedna po drugiej. Taki pojedynczy ciąg wykonania nazywa się **wątkiem** (ang. _thread_).

Nowoczesne procesory mają wiele rdzeni i mogą wykonywać wiele wątków **równocześnie**. Wielowątkowość pozwala programowi korzystać z tej możliwości.

**Przykład praktyczny — aplikacja okienkowa z pobieraniem pliku:**

Wyobraź sobie aplikację z przyciskiem „Pobierz plik". Bez wielowątkowości:

* użytkownik klika „Pobierz plik",
* program zaczyna pobierać plik — **cały program się zatrzymuje**,
* okno przestaje reagować na kliknięcia, nie można go nawet przesunąć,
* użytkownik widzi „zamrożoną" aplikację i myśli, że się zawiesiła,
* dopiero po zakończeniu pobierania program wraca do normalnego działania.

Z wielowątkowością:

* użytkownik klika „Pobierz plik",
* program uruchamia **drugi wątek**, który pobiera plik w tle,
* **główny wątek** nadal obsługuje interfejs — okno reaguje, można klikać inne przyciski,
* drugi wątek po zakończeniu pobierania powiadamia główny wątek,
* główny wątek wyświetla komunikat „Pobieranie zakończone".

```cpp
#include <iostream>
#include <string>
#include <thread>

void pobierzPlik(const std::string& url)
{
    // ... logika pobierania pliku ...
    std::cout << "Pobieranie zakończone: " << url << "\n";
}

void aplikacja()
{
    std::string url = "https://przyklad.pl/plik.zip";

    // Uruchamia pobieranie w osobnym wątku — główny wątek nie czeka
    std::thread watek(pobierzPlik, url);
    watek.detach(); // wątek działa w tle niezależnie

    // Główny wątek nadal obsługuje interfejs użytkownika
    // ...
}
```

Inne typowe zastosowania wielowątkowości:

* **renderowanie grafiki** — jeden wątek liczy fizykę, drugi rysuje obraz,
* **serwer sieciowy** — każde połączenie obsługiwane w osobnym wątku,
* **przetwarzanie danych** — duży zbiór danych dzielony między wątki i przetwarzany równolegle na wielu rdzeniach procesora.

***

##### Wyścig danych (data race)

Gdy wiele wątków jednocześnie korzysta z tych samych danych, może dojść do **wyścigu danych** (ang. _data race_) — sytuacji, w której co najmniej dwa wątki jednocześnie próbują odczytać lub zmodyfikować tę samą zmienną, a co najmniej jeden z nich ją modyfikuje.

Wyścig danych to **niezdefiniowane zachowanie** w C++ — program może działać pozornie poprawnie, dawać błędne wyniki, lub zawieszać się w trudny do przewidzenia sposób.

Przykład wyścigu danych:

```cpp
int licznik = 0;

// Wątek A i wątek B wykonują jednocześnie:
licznik++; // to NIE jest operacja atomowa — składa się z odczytu, dodania i zapisu
```

Jeśli oba wątki odczytają `licznik` w tym samym momencie (np. wartość `5`), oba dodadzą `1` i oba zapiszą `6` — zamiast oczekiwanego `7`. To klasyczny przykład wyścigu danych.

***

##### Mutex i sekcja krytyczna

Rozwiązaniem jest **mutex** (ang. _mutual exclusion_ — wzajemne wykluczanie). Mutex to obiekt synchronizacyjny, który gwarantuje, że w danym momencie **tylko jeden wątek** może wykonywać wybrany fragment kodu.

Ten chroniony fragment kodu nazywa się **sekcją krytyczną**.

Zasada działania:

* wątek **blokuje** (_lock_) mutex przed wejściem do sekcji krytycznej,
* jeśli mutex jest już zablokowany przez inny wątek — wątek **czeka**,
* po zakończeniu sekcji krytycznej wątek **zwalnia** (_unlock_) mutex,
* dopiero wtedy inny czekający wątek może wejść do sekcji krytycznej.

***

##### Zakleszczenie (deadlock)

**Zakleszczenie** (ang. _deadlock_) to sytuacja, w której dwa lub więcej wątków czeka na siebie nawzajem — każdy trzyma zasób, którego potrzebuje drugi.

Klasyczny przykład:

```cpp
// Wątek A: blokuje m1, potem czeka na m2
// Wątek B: blokuje m2, potem czeka na m1
// → oba wątki czekają w nieskończoność
```

Unikanie zakleszczeń to jeden z najtrudniejszych problemów programowania wielowątkowego.

***

#### `std::thread` — tworzenie i zarządzanie wątkami

`std::thread` to klasa reprezentująca wątek wykonania. Przyjmuje obiekt funkcyjny (funkcję, lambdę, funktor) i opcjonalnie argumenty, a następnie uruchamia go w nowym wątku.

```cpp
#include <thread>
#include <iostream>

void zadanie(int numer)
{
    std::cout << "Wątek " << numer << " działa\n";
}

int main()
{
    std::thread watek1(zadanie, 1); // uruchamia zadanie(1) w nowym wątku
    std::thread watek2(zadanie, 2); // uruchamia zadanie(2) w nowym wątku

    watek1.join(); // czeka na zakończenie wątku 1
    watek2.join(); // czeka na zakończenie wątku 2

    // Program kończy się dopiero po zakończeniu obu wątków
}
```

**`join()`** — wątek wywołujący czeka, aż dany wątek zakończy pracę. Jeśli obiekt `std::thread` zostanie zniszczony bez wywołania `join()` lub `detach()`, program wywołuje `std::terminate()`.

**`detach()`** — odłącza wątek; działa w tle niezależnie od obiektu `std::thread`. Po `detach()` nie można już czekać na zakończenie wątku.

Gdy potrzebny jest dostęp do mechanizmów specyficznych dla platformy (np. ustawienie priorytetu wątku), `std::thread::native_handle()` zwraca natywny uchwyt wątku (np. `pthread_t` na POSIX).

***

#### `std::mutex` i `std::lock_guard` — podstawowa synchronizacja

`std::mutex` to podstawowy mutex w C++11.

Bezpieczne użycie mutexa opiera się na zasadzie **RAII** — zamiast ręcznie wywoływać `lock()` i `unlock()`, używamy obiektów blokujących, które zwalniają mutex automatycznie przy wyjściu z zakresu (nawet jeśli wyjście następuje przez wyjątek).

`std::lock_guard` to najprostszy taki obiekt — blokuje mutex w konstruktorze i zwalnia w destruktorze:

```cpp
#include <mutex>
#include <thread>

int licznik = 0;
std::mutex mutexLicznika;

void zwieksz()
{
    std::lock_guard<std::mutex> blokada(mutexLicznika); // blokuje mutex
    licznik++; // sekcja krytyczna — tylko jeden wątek naraz
} // blokada zwolniona automatycznie

int main()
{
    std::thread w1(zwieksz);
    std::thread w2(zwieksz);

    w1.join();
    w2.join();

    // licznik == 2, gwarantowane
}
```

`std::unique_lock` to bardziej elastyczna wersja `std::lock_guard`: pozwala na ręczne zwalnianie i ponowne blokowanie mutexa, odroczenie blokowania oraz próbę blokowania bez czekania (`try_lock`). Jest wymagany przez zmienne warunkowe.

Dostępne są też inne warianty mutexa:

* `std::recursive_mutex` — pozwala temu samemu wątkowi zablokować mutex wielokrotnie,
* `std::timed_mutex` — pozwala na próbę blokowania z timeoutem (`try_lock_for`, `try_lock_until`),
* `std::recursive_timed_mutex` — łączy obie powyższe właściwości.

***

#### Zmienne warunkowe — oczekiwanie na zdarzenie

`std::condition_variable` pozwala wątkowi **czekać** na spełnienie warunku, zamiast aktywnie sprawdzać go w pętli (co marnuje czas procesora).

Typowy wzorzec producent–konsument:

```cpp
#include <condition_variable>
#include <mutex>
#include <queue>

std::queue<int> kolejka;
std::mutex m;
std::condition_variable cv;

// Producent — dodaje dane i powiadamia konsumenta
void producent()
{
    {
        std::lock_guard<std::mutex> blokada(m);
        kolejka.push(42);
    }
    cv.notify_one(); // budzi jeden czekający wątek
}

// Konsument — czeka na dane
void konsument()
{
    std::unique_lock<std::mutex> blokada(m);
    cv.wait(blokada, [] { return !kolejka.empty(); }); // czeka aż kolejka nie będzie pusta
    int wartosc = kolejka.front();
    kolejka.pop();
}
```

`std::condition_variable_any` działa z dowolnym typem blokady (nie tylko z `std::unique_lock<std::mutex>`).

***

#### Operacje atomowe — synchronizacja bez mutexa

Dla prostych operacji na pojedynczych zmiennych mutex bywa nadmiarowy. C++11 wprowadza **operacje atomowe** — operacje gwarantowane jako niepodzielne, wykonywane jako całość bez możliwości przerwania przez inny wątek.

```cpp
#include <atomic>

std::atomic<int> licznik(0);

void zwieksz()
{
    licznik++; // atomowe — bezpieczne bez mutexa
}
```

Szablon `std::atomic<T>` działa dla typów całkowitych, wskaźników, `bool` i ogólnie dla każdego typu **trywialnie kopiowalnego** (ang. _trivially copyable_). Dla większych typów implementacja może po cichu użyć wewnętrznego mutexa — sprawdza to funkcja `is_lock_free()`. Złożone struktury zwykle nadal chroni się zwykłym mutexem.

Operacje atomowe pozwalają też określić **wymagania widoczności pamięci** (ang. _memory ordering_) — czyli gwarancje co do kolejności, w jakiej zmiany w pamięci stają się widoczne dla innych wątków. Domyślne `memory_order_seq_cst` daje najsilniejsze gwarancje i jest bezpieczne w typowym użyciu.

***

#### `std::future`, `std::promise`, `std::async` — wyniki asynchroniczne

Często chcemy uruchomić zadanie w tle i później pobrać jego wynik.

`std::async` to najprostszy sposób:

```cpp
#include <future>
#include <iostream>

int oblicz()
{
    return 6 * 7;
}

int main()
{
    // Uruchamia oblicz() asynchronicznie (potencjalnie w nowym wątku)
    std::future<int> wynik = std::async(std::launch::async, oblicz);

    // ... można tu robić inne rzeczy ...

    std::cout << wynik.get() << "\n"; // czeka na wynik i go pobiera
}
```

`std::future<T>` reprezentuje wartość, która będzie dostępna w przyszłości. `get()` blokuje wątek wywołujący, dopóki wynik nie jest gotowy.

`std::promise<T>` i `std::future<T>` pozwalają na ręczne przekazywanie wartości między wątkami:

```cpp
#include <future>
#include <iostream>
#include <thread>

std::promise<int> obietnica;
std::future<int> wynik = obietnica.get_future();

std::thread watek([&obietnica]()
{
    obietnica.set_value(42); // przekazuje wynik do future
});

std::cout << wynik.get() << "\n"; // odbiera wynik
watek.join();
```

`std::packaged_task<T>` opakowuje obiekt funkcyjny tak, aby jego wynik był dostępny przez `std::future`. Przydatne przy budowaniu kolejek zadań.

> **Nota praktyczna:** bardziej zaawansowane mechanizmy wysokopoziomowe (np. pule wątków) nie zostały ustandaryzowane w C++11. Oczekuje się, że będą budowane na podstawie tych podstawowych mechanizmów.

***

#### Uzupełnienie (C++11): `std::lock`, `std::call_once` i `std::this_thread`

* **`std::lock(m1, m2)`** — blokuje kilka mutexów naraz, bez ryzyka zakleszczenia. Zablokowane mutexy przekazuje się potem do `lock_guard` z flagą `std::adopt_lock` (od C++17 wygodniej użyć `std::scoped_lock`, opisanego niżej):

```cpp
std::lock(m1, m2); // blokuje oba mutexy bezpiecznie
std::lock_guard<std::mutex> b1(m1, std::adopt_lock); // przejmuje już zablokowany mutex
std::lock_guard<std::mutex> b2(m2, std::adopt_lock);
```

* **`std::call_once`** i **`std::once_flag`** — gwarantują, że dana funkcja wykona się dokładnie raz, nawet gdy wywoła ją wiele wątków jednocześnie:

```cpp
std::once_flag flagaInicjalizacji;

void inicjalizuj()
{
    // Tylko pierwszy wątek wykona lambdę; pozostałe poczekają na jej zakończenie.
    std::call_once(flagaInicjalizacji, []() { std::cout << "Jednorazowa inicjalizacja\n"; });
}
```

* **`std::this_thread`** — funkcje działające na bieżącym wątku: `get_id()` (identyfikator), `sleep_for(czas)` i `sleep_until(moment)` (uśpienie), `yield()` (oddanie czasu procesora innym wątkom). Liczbę dostępnych wątków sprzętowych zwraca `std::thread::hardware_concurrency()`.

Dodatkowo od C++11 inicjalizacja zmiennych lokalnych `static` jest **bezpieczna wątkowo** — kompilator sam dba o to, by zainicjalizować je tylko raz.

***

#### Uzupełnienie (C++14): drobne poprawki

C++14 nie wprowadza dużych zmian w mechanizmach wielowątkowych, ale przynosi kilka praktycznych ulepszeń:

* Doprecyzowano zachowanie destruktora `std::future` zwróconego przez `std::async`. W C++11 przepis o tym był sformułowany niejasno, więc implementacje różniły się w tym, czy zniszczenie takiego `std::future` blokuje wątek, czy nie. Prowadziło to do subtelnego błędu:

```cpp
  std::async(std::launch::async, zadanie); // wynik ignorowany — tymczasowy future
                                           // natychmiast zniszczony
```

Tymczasowy obiekt `std::future` jest tu tworzony i od razu niszczony — w C++11 niektóre implementacje nie czekały wtedy na zakończenie zadania, co dawało nieprzenośne zachowanie programu (zależne od kompilatora). C++14 precyzuje: destruktor `std::future` zwróconego przez `std::async` **blokuje** aż zadanie zakończy pracę. W praktyce zapis powyżej działa więc synchronicznie — jak zwykłe wywołanie funkcji. Dotyczy to tylko `future` zwróconych przez `std::async`; zwykły `std::future` uzyskany z `std::promise` nie blokuje w destruktorze.

Aby uniknąć tego problemu, zawsze przechowuj wynik `std::async`:

```cpp
  auto wynik = std::async(std::launch::async, zadanie); // poprawnie
```

* Dodano **`std::shared_timed_mutex`** — mutex obsługujący wielu czytających i jednego zapisującego (tak samo jak `std::shared_mutex` z C++17), ale dodatkowo z obsługą timeoutów (`try_lock_for`, `try_lock_until`). Pozwala to na próbę zablokowania mutexa przez określony czas, zamiast czekania w nieskończoność.

> **Nota:** `std::shared_timed_mutex` zostało wprowadzone w C++14, ale od C++17 preferowanym, lżejszym odpowiednikiem jest `std::shared_mutex`. `shared_timed_mutex` pozostaje częścią biblioteki i nie jest oznaczone jako przestarzałe.

***

#### (C++17): `std::shared_mutex` i `std::scoped_lock`

##### `std::shared_mutex` i `std::shared_lock` — wielu czytających, jeden zapisujący

W wielu programach wielowątkowych dane są często **czytane**, a rzadko **modyfikowane**. W takim przypadku użycie zwykłego `std::mutex` jest zbyt restrykcyjne — blokuje wszystkich, nawet gdy kilka wątków chce tylko czytać te same dane jednocześnie (co jest bezpieczne).

`std::shared_mutex` rozwiązuje ten problem, rozróżniając dwa tryby dostępu:

* **tryb współdzielony** (_shared_) — wiele wątków może jednocześnie trzymać blokadę do **odczytu**; żaden z nich nie może modyfikować danych,
* **tryb wyłączny** (_exclusive_) — tylko jeden wątek trzyma blokadę do **zapisu**; żaden inny wątek nie może ani czytać, ani pisać.

Do blokowania w trybie współdzielonym służy `std::shared_lock`, a do trybu wyłącznego — `std::unique_lock` lub `std::lock_guard` (tak samo jak przy zwykłym mutexie).

```cpp
#include <shared_mutex>
#include <mutex>
#include <string>

std::shared_mutex mutexDanych;
std::string wspolneDane = "poczatkowa wartosc";

// Wątek czytający — może działać równolegle z innymi czytającymi
void czytaj()
{
    std::shared_lock blokada(mutexDanych); // tryb współdzielony
    auto kopia = wspolneDane;             // bezpieczny odczyt
} // blokada zwolniona automatycznie

// Wątek zapisujący — wymaga wyłącznego dostępu
void zapisz(const std::string& nowaWartosc)
{
    std::unique_lock blokada(mutexDanych); // tryb wyłączny
    wspolneDane = nowaWartosc;
} // blokada zwolniona automatycznie
```

> **Uwaga:** `std::shared_timed_mutex` (C++14) oferuje te same możliwości, ale dodatkowo obsługuje timeouty (`try_lock_for`, `try_lock_until`). Jeśli timeouty nie są potrzebne, `std::shared_mutex` (C++17) jest lżejszym i preferowanym wyborem.

***

##### `std::scoped_lock` — jednoczesne blokowanie wielu mutexów bez zakleszczenia

Klasyczny problem z wieloma mutexami: jeśli dwa wątki próbują zablokować te same mutexy w **odwrotnej kolejności**, mogą się wzajemnie zablokować (zakleszczenie, ang. _deadlock_).

```cpp
// Wątek A blokuje najpierw m1, potem m2
// Wątek B blokuje najpierw m2, potem m1
// → oba wątki czekają na siebie nawzajem → deadlock
```

C++17 rozwiązuje ten problem przez `std::scoped_lock`, który blokuje **wszystkie podane mutexy jednocześnie** przy użyciu algorytmu unikania zakleszczeń:

```cpp
#include <mutex>

std::mutex m1, m2;

void funkcja()
{
    std::scoped_lock blokada(m1, m2); // oba mutexy zablokowane bezpiecznie jednocześnie
    // sekcja krytyczna
} // oba mutexy zwolnione automatycznie
```

`std::scoped_lock` jest uogólnieniem `std::lock_guard` na wiele mutexów. Dla jednego mutexa zachowuje się identycznie jak `std::lock_guard`.

***

#### (C++20): `std::jthread` i stop tokens

##### `std::jthread` — wątek z automatycznym `join()`

`std::thread` wymaga jawnego wywołania `join()` lub `detach()` przed zniszczeniem obiektu — pominięcie tego powoduje wywołanie `std::terminate()`. Jest to częste źródło błędów, szczególnie gdy wyjątek przerwie normalny przepływ programu.

`std::jthread` rozwiązuje ten problem: w destruktorze automatycznie wywołuje najpierw `request_stop()` (patrz niżej), a potem `join()` — analogicznie do RAII w blokadach mutexów:

```cpp
#include <thread>

void zadanie() { /* ... */ }

int main()
{
    std::jthread watek(zadanie);
    // watek.join() wywołane automatycznie na końcu zakresu
    // nawet jeśli wystąpi wyjątek
}
```

***

##### Stop tokens — ustandaryzowane anulowanie wątków

Przed C++20 nie było standardowego sposobu na poproszenie wątku o zakończenie pracy. Programiści używali zmiennych atomowych lub flag — każdy na swój sposób.

C++20 wprowadza ustandaryzowany mechanizm:

* `std::stop_source` — źródło sygnału zatrzymania; wywołanie `request_stop()` wysyła żądanie zatrzymania,
* `std::stop_token` — token przekazywany do wątku; wątek sprawdza `token.stop_requested()` i kończy pracę gdy to konieczne.

`std::jthread` automatycznie przekazuje `std::stop_token` do funkcji wątku, jeśli ta go przyjmuje:

```cpp
#include <thread>
#include <chrono>

void zadanie(std::stop_token token)
{
    while (!token.stop_requested())
    {
        // wykonuj pracę...
    }
    // wątek kończy się grzecznie po otrzymaniu żądania zatrzymania
}

int main()
{
    std::jthread watek(zadanie);
    // ... po jakimś czasie ...
    watek.request_stop(); // wysyła żądanie zatrzymania
    // destruktor jthread czeka na zakończenie wątku
}
```

***

##### Nowe prymitywy synchronizacji

* `std::latch` (`<latch>`) — jednorazowa bariera: wątki czekają, aż licznik spadnie do zera, po czym bariera otwiera się na stałe. Przydatna do synchronizacji startu grupy wątków lub oczekiwania na zakończenie zestawu zadań.

* `std::barrier` (`<barrier>`) — bariera wielokrotnego użytku: wszystkie wątki czekają aż każdy z nich dotrze do punktu synchronizacji, po czym wszystkie ruszają dalej. Przydatna w algorytmach iteracyjnych, gdzie każda iteracja musi być ukończona przez wszystkie wątki przed rozpoczęciem następnej.

* `std::counting_semaphore` (`<semaphore>`) — uogólniony licznik dostępu: pozwala ograniczyć liczbę wątków mogących jednocześnie wykonywać dany fragment kodu. `std::binary_semaphore` to uproszczona wersja dla wartości 0/1.

Przykład z `std::latch` — wątek główny czeka, aż trzech pracowników skończy zadanie:

```cpp
#include <latch>
#include <thread>
#include <vector>

std::latch zatrzask(3); // czeka na trzy sygnały

void pracownik()
{
    // ... praca ...
    zatrzask.count_down(); // zmniejsza licznik o 1
}

int main()
{
    std::vector<std::jthread> watki;

    for (int i = 0; i < 3; ++i)
    {
        watki.emplace_back(pracownik);
    }

    zatrzask.wait(); // czeka, aż licznik spadnie do zera
}
```

***

#### Uzupełnienie (C++20): ulepszenia atomików

C++20 wprowadza drobne rozszerzenia operacji atomowych:

* `std::atomic` zyskuje operacje `wait()`, `notify_one()` i `notify_all()`, pozwalające wątkowi czekać na zmianę wartości atomowej bez użycia mutexa i zmiennej warunkowej — prostszy i wydajniejszy alternatywny wzorzec dla prostych przypadków synchronizacji (to samo dotyczy `std::atomic_flag`, który dostał też `test()`),
* `std::atomic_ref<T>` — atomowy „widok” zwykłej zmiennej: na czas jego życia dostęp do zmiennej przez `atomic_ref` jest atomowy, choć sama zmienna nie jest typu `std::atomic`:

```cpp
int zwykla = 0;

std::atomic_ref<int> atomowa(zwykla); // atomowy dostęp do zwykłej zmiennej
atomowa++;                            // operacja atomowa
```

* `std::atomic<std::shared_ptr<T>>` i `std::atomic<std::weak_ptr<T>>` — patrz sekcja o inteligentnych wskaźnikach,
* domyślny konstruktor `std::atomic<T>` inicjalizuje wartość (przed C++20 zmienna miała wartość nieokreśloną).

#### Uzupełnienie (C++26): nowe operacje atomowe

* **`fetch_max` i `fetch_min`** — atomowo ustawiają wartość na większą (mniejszą) z dotychczasowej i podanej, zwracając wartość poprzednią. Dotąd wymagało to pętli z `compare_exchange`; dostępne dla `std::atomic` i `std::atomic_ref` (liczby całkowite i wskaźniki):

```cpp
std::atomic<int> maksimum = 0;

void zglos(int wartosc)
{
    maksimum.fetch_max(wartosc);    // atomowo: maksimum = max(maksimum, wartosc)
}
```

* `std::atomic_ref::address()` zwraca adres obiektu, do którego `atomic_ref` się odnosi,
* `std::atomic` i `std::atomic_ref` mogą mieć typ z kwalifikatorem `const` (np. `std::atomic_ref<const int>` — odczyt bez zapisu),
* `std::atomic` i `std::atomic_ref` działają w `constexpr`.

#### (C++26): bezpieczne zwalnianie pamięci bez blokad — wskaźniki hazardowe i RCU

W strukturach „bez blokad” (ang. _lock-free_) pojawia się trudny problem: wątek A czyta węzeł, a wątek B w tym czasie go usuwa i zwalnia pamięć. Wątek A trzyma wtedy wiszący wskaźnik. Nie można więc po prostu użyć `delete`, a `std::shared_ptr` z licznikiem odwołań bywa zbyt wolny. C++26 dodaje dwa **standardowe mechanizmy bezpiecznego odzyskiwania pamięci**. Oba są przeznaczone głównie dla autorów bibliotek.

##### Wskaźniki hazardowe (`<hazard_pointer>`)

Wątek czytający **ogłasza**, którego obiektu używa („wskaźnik hazardowy”). Wątek usuwający nie zwalnia obiektu od razu, tylko go **wycofuje** (`retire`), a biblioteka zwolni go, gdy nikt już go nie chroni:

```cpp
#include <atomic>
#include <hazard_pointer>

struct Wezel : std::hazard_pointer_obj_base<Wezel>      // klasa bazowa dostarcza funkcję retire()
{
    int wartosc;
};

std::atomic<Wezel*> glowa{nullptr};

int odczytaj()
{
    std::hazard_pointer ochrona = std::make_hazard_pointer();   // zajmuje "slot" ochrony
    Wezel* w = ochrona.protect(glowa);                          // chroni obiekt, który wskazuje glowa
    return w ? w->wartosc : -1;                                 // bezpieczny odczyt
}   // destruktor zdejmuje ochronę

void usun()
{
    Wezel* stary = glowa.exchange(nullptr);
    if (stary)
    {
        stary->retire();      // zwolnienie nastąpi dopiero, gdy żaden wskaźnik hazardowy nie chroni węzła
    }
}
```

##### RCU (`<rcu>`)

RCU (ang. _Read-Copy-Update_ — czytaj, kopiuj, aktualizuj) sprawdza się, gdy dane są **czytane bardzo często, a zmieniane rzadko** (konfiguracja, tablice routingu). Czytający wchodzą w „sekcję czytania” praktycznie bez kosztów, a piszący tworzy nową wersję danych, podmienia wskaźnik i wycofuje starą wersję, która zostanie zniszczona po zakończeniu wszystkich bieżących odczytów:

```cpp
#include <atomic>
#include <rcu>

struct Konfiguracja
{
    int limit;
};

std::atomic<Konfiguracja*> biezaca{new Konfiguracja{10}};

int czytaj_limit()
{
    std::rcu_reader czytajacy;                  // początek sekcji czytania (RAII; koniec w destruktorze)
    return biezaca.load()->limit;
}

void ustaw_limit(int nowy)
{
    Konfiguracja* nowa = new Konfiguracja{nowy};
    Konfiguracja* stara = biezaca.exchange(nowa);    // czytający od teraz widzą nową wersję
    std::rcu_retire(stara);                          // starą zniszczy biblioteka, gdy skończą się odczyty
}
```

> **Dostępność:** biblioteki referencyjne to Folly (wskaźniki hazardowe) i liburcu; w głównych bibliotekach standardowych brak jeszcze pełnych implementacji.

#### (C++26): `std::execution` — asynchroniczne programowanie z nadawcami i odbiorcami

To największy dodatek biblioteczny C++26 i długo oczekiwany „wspólny model” programowania asynchronicznego. Wyjaśniamy go na poziomie wprowadzenia.

##### Skąd potrzeba?

Mamy już `std::thread`, `std::async`/`std::future`, `std::jthread` i korutyny, ale **każde z nich rozwiązuje inny kawałek problemu** i trudno je ze sobą łączyć:

* `std::async` zwraca `std::future`, którego pobranie wyniku **blokuje** wątek, a kilku kroków nie da się połączyć bez kolejnego blokowania,
* wątki trzeba samemu zarządzać i synchronizować,
* nie ma jednego sposobu na wskazanie, **gdzie** (na jakiej puli wątków, procesorze graficznym, pętli zdarzeń) ma się coś wykonać.

`std::execution` (nagłówek `<execution>`) wprowadza jeden model, w którym asynchroniczną pracę **opisuje się**, składa z kawałków i dopiero potem uruchamia.

##### Trzy pojęcia

* **planista** (ang. _scheduler_) — „miejsce, gdzie można wykonać pracę” (pula wątków, jeden wątek, GPU),
* **nadawca** (ang. _sender_) — **opis** pracy asynchronicznej, która kiedyś wyśle wynik: wartość, błąd albo sygnał „anulowano”. Sam opis niczego nie uruchamia — nadawca jest _leniwy_,
* **odbiorca** (ang. _receiver_) — ten, który wynik otrzymuje. Na co dzień rzadko piszesz go samodzielnie: robią to algorytmy biblioteki.

Nadawców łączy się w łańcuchy za pomocą operatora `|` i **algorytmów nadawców**:

| Algorytm                          | Co robi                                                              |
| --------------------------------- | -------------------------------------------------------------------- |
| `schedule(planista)`              | nadawca, który „startuje” pracę na danym planiście                   |
| `just(wartosci…)`                 | nadawca natychmiast wysyłający podane wartości                       |
| `then(funkcja)`                   | wykonuje funkcję na wyniku poprzedniego kroku (jak `transform`)      |
| `let_value(funkcja)`              | funkcja zwraca **kolejnego nadawcę** (praca zależna od wyniku)       |
| `when_all(a, b, …)`               | czeka na wszystkich nadawców i łączy ich wyniki                      |
| `starts_on`, `continues_on`, `on` | zmieniają planistę, na którym pracuje dalszy ciąg                    |
| `bulk(n, funkcja)`                | wykonuje funkcję `n` razy równolegle                                 |
| `upon_error`, `let_error`         | obsługa błędu                                                        |
| `std::this_thread::sync_wait`     | **uruchamia** łańcuch i blokuje wątek, aż się zakończy; zwraca wynik |

##### Przykład: łańcuch obliczeń

```cpp
#include <execution>
#include <iostream>
#include <thread>

namespace wyk = std::execution;                          // skrót nazwy przestrzeni

int main()
{
    // planista dostarczany przez implementację: pula wątków systemu
    wyk::scheduler auto planista = wyk::get_parallel_scheduler();

    // OPIS pracy: nic jeszcze się nie wykonuje
    wyk::sender auto praca = wyk::schedule(planista)             // zacznij na puli wątków
                           | wyk::then([] { return 21; })        // krok 1: wynik 21
                           | wyk::then([](int x) { return x * 2; });   // krok 2: 21 * 2

    // URUCHOMIENIE i oczekiwanie na wynik; sync_wait zwraca std::optional<std::tuple<...>>
    auto [wynik] = std::this_thread::sync_wait(std::move(praca)).value();

    std::cout << wynik << "\n";                                  // 42
}
```

Łączenie dwóch niezależnych prac, które mogą trwać równolegle:

```cpp
auto a = wyk::schedule(planista) | wyk::then([] { return 20; });
auto b = wyk::schedule(planista) | wyk::then([] { return 22; });

// when_all uruchamia a i b równolegle i przekazuje oba wyniki do następnego kroku
auto suma = wyk::when_all(std::move(a), std::move(b))
          | wyk::then([](int x, int y) { return x + y; });

auto [wynik] = std::this_thread::sync_wait(std::move(suma)).value();    // 42
```

##### Korutyny jako nadawcy: `std::execution::task`

Zamiast składać łańcuch operatorem `|`, można napisać zwykły kod sekwencyjny z `co_await` (patrz sekcja „Korutyny”) — typ `std::execution::task<T>` jest korutyną, która sama jest nadawcą:

```cpp
wyk::task<int> oblicz()
{
    int a = co_await wyk::just(20);        // czeka (bez blokowania wątku) na wynik nadawcy
    int b = co_await wyk::just(22);
    co_return a + b;
}

auto [wynik] = std::this_thread::sync_wait(oblicz()).value();    // 42
```

##### Anulowanie, błędy i zakresy asynchroniczne

* każdy nadawca może zakończyć się na **trzy sposoby**: wartością, błędem albo „zatrzymaniem” (anulowaniem). Anulowanie korzysta ze znanych z C++20 `std::stop_token`/`std::stop_source`,
* błędy nie przechodzą przez wyjątki, lecz osobny kanał — obsługuje je `upon_error` / `let_error`,
* **zakresy asynchroniczne** (`std::execution::counting_scope`, `simple_counting_scope`, funkcje `spawn` i `associate`) pozwalają uruchomić pracę „w tle” i bezpiecznie poczekać na jej zakończenie,
* `std::execution::run_loop` to prosta pętla zdarzeń, a `parallel_scheduler` — domyślna pula wątków implementacji.

##### Uwagi praktyczne

* Przestrzeń nazw `std::execution` istniała już od C++17 (zawiera `par`, `seq`, `par_unseq` — **polityki wykonania** równoległych algorytmów STL). Dalsze elementy opisane tutaj dołączają się do niej, a polityki zostają bez zmian.
* To model przede wszystkim dla bibliotek i zaawansowanych aplikacji. W zwykłym kodzie nadal wystarczą `std::jthread` i `std::async`, dopóki nie pojawi się potrzeba składania wielu asynchronicznych kroków.
* W materiałach sprzed 2026 roku mechanizm występuje pod nazwą „senders/receivers” lub P2300; biblioteki referencyjne to **stdexec** (NVIDIA) i **beman::execution**.

> **Dostępność:** na dzień pisania żadna z głównych bibliotek standardowych nie ma kompletnej implementacji (GCC 16 jej nie zawiera); do nauki i eksperymentów używa się bibliotek `stdexec` lub `beman::execution`.

***

### Typy krotek (Tuple types)

Krotki to kolekcje heterogenicznych obiektów o ustalonej liczbie elementów — można je traktować jako uogólnienie pól struktury.

Wersja krotek w TR1 korzystała z technik wymagających z góry określonego maksymalnego rozmiaru i sporej ilości kodu opartego na makrach.
Dzięki szablonom wariadycznym w C++11 deklaracja krotki jest prosta i nie wymaga jawnego limitu liczby typów:

```cpp
namespace std
{
    template <class... Typy>
    class tuple;
}
```

Przykład definicji i użycia:

```cpp
typedef std::tuple<int, double, long&, const char*> KrotkaTestowa;

long dlugi = 12;
KrotkaTestowa dowod(18, 6.5, dlugi, "Ciao!");

dlugi = std::get<0>(dowod); // Przypisuje do 'dlugi' wartość 18.
std::get<3>(dowod) = " Pięknie!"; // Modyfikuje czwarty element krotki.
```

Kilka ważnych uwag:

* Można tworzyć krotkę bez podawania wartości elementów tylko wtedy, gdy typy elementów mają konstruktory domyślne.

* Można przypisać jedną krotkę do drugiej:

  * jeśli typy krotek są identyczne, każdy element musi mieć konstruktor kopiujący,
  * jeśli typy różnią się, elementy po prawej stronie muszą być konwertowalne do odpowiadających typów po lewej lub typ po lewej musi mieć odpowiedni konstruktor.

Przykład konwersji elementów:

```cpp
typedef std::tuple<int, double, std::string> Krotka1;
Krotka1 k1;

typedef std::tuple<char, short, const char*> Krotka2;
Krotka2 k2('X', 2, "Hola!");

k1 = k2; // OK: pierwsze dwa elementy da się skonwertować,
         // trzeci można skonstruować z 'const char *'.
```

Dodatkowe narzędzia:

* `std::make_tuple` — tworzy `std::tuple` z dedukcją typów,
* `auto` ułatwia deklarację zmiennych przechowujących krotki,
* `std::tie` tworzy krotki referencji do l‑value, co ułatwia rozpakowywanie krotek,
* `std::ignore` pozwala pominąć elementy podczas rozpakowywania,
* `std::tuple_cat` skleja kilka krotek w jedną,
* `std::forward_as_tuple` tworzy krotkę referencji do przekazanych argumentów (z zachowaniem kategorii wartości).

Przykład:

```cpp
#include <iostream>
#include <string>
#include <tuple>

using std::string;

auto rekord = std::make_tuple("Hari Ram", "New Delhi", 3.5, 'A');

string imie;
float gpa;
char ocena;

std::tie(imie, std::ignore, gpa, ocena) = rekord; // std::ignore pomija nazwę miejsca

std::cout << imie << ' ' << gpa << ' ' << ocena << std::endl;
```

Dostępne są operatory relacyjne (dla krotek o tej samej liczbie elementów) oraz dwie metafunkcje kompilacyjne:

* `std::tuple_size<T>::value` — zwraca liczbę elementów w krotce `T`,
* `std::tuple_element<I, T>::type` — zwraca typ elementu o indeksie `I` w krotce `T`.

#### (C++14): pobieranie elementu krotki po typie (`std::get<T>`)

W C++11 elementy `std::tuple` można było pobierać wyłącznie za pomocą indeksu:

```cpp
auto x = std::get<2>(t);
```

C++14 rozszerza `std::get` o możliwość pobierania elementu **po typie**:

```cpp
using std::string;
using std::tuple;

tuple<string, string, int> t("foo", "bar", 7);

int liczba = std::get<int>(t); // OK — jedyny element typu int
int liczba2 = std::get<2>(t);  // nadal działa jak wcześniej
```

Jeśli krotka zawiera **więcej niż jeden element danego typu**, wywołanie `std::get<T>` powoduje **błąd kompilacji**:

```cpp
string s = std::get<string>(t); // błąd: typ string jest niejednoznaczny
```

Mechanizm ten poprawia czytelność kodu i eliminuje konieczność pamiętania indeksów, o ile typy w krotce są unikalne.

***

#### Uzupełnienie (C++14): `std::make_tuple` jako częściowo `constexpr`

W C++11 funkcja `std::make_tuple` nie była funkcją `constexpr`, co uniemożliwiało tworzenie krotek w kontekście stałoczasowym.

C++14 częściowo to zmienia — `std::make_tuple` staje się **`constexpr` tam, gdzie to możliwe**, co pozwala tworzyć proste krotki w czasie kompilacji:

```cpp
constexpr auto t = std::make_tuple(1, 2.5, 'x'); // OK w C++14
```

Ograniczenia wynikają z tego, że `constexpr` zależy od tego, czy wszystkie elementy krotki są `constexpr`‑konstruktywne.

***

#### Uzupełnienie (C++17/20/23)

* **C++17** — dedukcja argumentów szablonu klasy: `std::tuple k(1, 2.5, "a");` bez podawania typów. Dodano też `std::apply` (wywołuje funkcję, przekazując elementy krotki jako argumenty), `std::make_from_tuple` (tworzy obiekt z elementów krotki) oraz wiązania strukturalne (`auto [a, b, c] = krotka;`). Większość operacji na krotkach jest `constexpr`:

```cpp
auto krotka = std::make_tuple(2, 3);
int suma = std::apply([](int a, int b) { return a + b; }, krotka); // 5
```

* **C++20** — operatory porównań krotek są generowane z `operator<=>`.
* **C++23** — pojęcie _tuple-like_: `std::pair`, `std::tuple`, `std::array` i `std::ranges::subrange` można wzajemnie konstruować i przypisywać; `std::format` i `std::print` potrafią wypisywać `std::pair` i `std::tuple`.

***

### Hash tables

Dodanie tablic mieszających (unordered associative containers) było jednym z najczęściej zgłaszanych postulatów.
Nie trafiły do C++03 wyłącznie z powodu ograniczeń czasowych.

Choć w najgorszym przypadku (przy wielu kolizjach) tablice mieszające są mniej wydajne niż zrównoważone drzewa, w wielu praktycznych zastosowaniach działają szybciej.

Kolizje są obsługiwane wyłącznie przez **łańcuchowanie liniowe**, ponieważ komitet uznał, że standaryzowanie rozwiązań z otwartym adresowaniem wprowadza zbyt wiele problemów (zwłaszcza przy usuwaniu elementów).

Aby uniknąć konfliktów nazw z bibliotekami niestandardowymi, użyto przedrostka **`unordered`** zamiast **`hash`**.

Nowa biblioteka udostępnia cztery typy kontenerów unordered:

| Typ kontenera             | Wartość powiązana | Klucze równoważne |
| ------------------------- | ----------------- | ----------------- |
| `std::unordered_set`      | Nie               | Nie               |
| `std::unordered_multiset` | Nie               | Tak               |
| `std::unordered_map`      | Tak               | Nie               |
| `std::unordered_multimap` | Tak               | Tak               |

Nowe klasy spełniają wszystkie wymagania kontenera i udostępniają metody takie jak `insert`, `erase`, `begin`, `end`.

Ta funkcja nie wymagała rozszerzeń rdzenia języka — jedynie niewielkiego rozszerzenia nagłówka `<functional>` oraz dodania `<unordered_set>` i `<unordered_map>`.

Przykład użycia:

```cpp
#include <iostream>
#include <string>
#include <unordered_map>

int main()
{
    std::unordered_map<std::string, int> wiek; // klucz: imię, wartość: wiek

    wiek["Ala"] = 30;        // wstawienie (lub zmiana) elementu
    wiek.insert({"Jan", 25}); // wstawienie pary klucz–wartość

    auto it = wiek.find("Ala"); // średnio stały czas wyszukiwania
    if (it != wiek.end())
    {
        std::cout << it->second << "\n"; // 30
    }
}
```

Własny typ może być kluczem, jeśli dostarczymy specjalizację `std::hash` oraz `operator==`.

#### Uzupełnienie (C++17/20/23)

* **C++17** — w mapach dodano `try_emplace` i `insert_or_assign`, a we wszystkich kontenerach asocjacyjnych **uchwyty węzłów** (ang. _node handles_): `extract()` wyjmuje węzeł z kontenera bez kopiowania i bez dealokacji, a `merge()` przenosi węzły z jednego kontenera do drugiego. Przez uchwyt można nawet zmienić klucz elementu.
* **C++20** — `contains()` (sprawdza, czy klucz istnieje), `std::erase_if(kontener, predykat)` oraz wyszukiwanie heterogeniczne (np. `find` z kluczem typu `std::string_view` w mapie z kluczem `std::string`, bez tworzenia tymczasowego `std::string`; wymaga „przezroczystych” obiektów `hash` i `equal`).
* **C++23** — heterogeniczne wersje `erase()` i `extract()`.

***

### std::array i std::forward_list

Poza tablicami mieszającymi do biblioteki dodano jeszcze dwa kontenery:

* **`std::array`** — kontener o stałym rozmiarze, bardziej wydajny niż `std::vector` w scenariuszach, gdzie rozmiar jest znany i stały, a jednocześnie bezpieczniejszy i wygodniejszy w użyciu niż tablica w stylu C.
* **`std::forward_list`** — lista jednokierunkowa, która zajmuje mniej pamięci niż dwukierunkowa `std::list`, gdy nie potrzebujemy iteracji dwukierunkowej.

Przykład:

```cpp
#include <array>
#include <forward_list>

std::array<int, 3> tablica = { 1, 2, 3 };   // rozmiar jest częścią typu, elementy leżą w obiekcie (bez sterty)
std::forward_list<int> lista = { 1, 2, 3 }; // brak size() i push_back — tylko push_front i insert_after
lista.push_front(0);                        // lista: 0, 1, 2, 3
```

#### Uzupełnienie (C++17/20)

* **C++17** — dedukcja argumentów szablonu: `std::array a = { 1, 2, 3 };` (typ `std::array<int, 3>`); funkcje dostępu (`operator[]`, `begin`, `data`) są `constexpr`.
* **C++20** — `std::to_array` (tworzy `std::array` z tablicy w stylu C lub listy), kolejne operacje `constexpr` (m.in. `fill`, `swap`) oraz `std::erase` i `std::erase_if` dla `std::forward_list` i pozostałych kontenerów.

***

### Wyrażenia regularne (Regular expressions)

Nowa biblioteka, dostępna w nagłówku `<regex>`, wprowadza kilka klas:

* wyrażenia regularne reprezentuje szablon `std::regex`,
* dopasowania reprezentuje `std::match_results`,
* `std::regex_iterator` służy do iterowania po wszystkich dopasowaniach wyrażenia.

Funkcja `std::regex_search` służy do wyszukiwania, a `std::regex_replace` do operacji „znajdź i zamień”, zwracając nowy łańcuch.

Przykład użycia `std::regex_iterator`:

```cpp
#include <cstring>
#include <iostream>
#include <regex>
#include <string>

using std::cregex_iterator;
using std::regex;
using std::string;

const char* wzorzec = R"([^ ,.\t\n]+)"; // znajdź słowa oddzielone spacją, przecinkiem, kropką, tabem, nową linią

regex re(wzorzec); // rzuca wyjątek przy niepoprawnym wzorcu

const char* tekst = "Unseen University - Ankh-Morpork";

// Użyj regex_iterator, aby zidentyfikować wszystkie słowa w 'tekst' rozdzielone znakami z 'wzorzec'.
// Iterator skonstruowany domyślnie (cregex_iterator()) oznacza koniec dopasowań.
for (cregex_iterator iter(tekst, tekst + std::strlen(tekst), re); iter != cregex_iterator(); ++iter)
{
    string dopasowanie = iter->str();
    std::cout << dopasowanie << std::endl;
}
```

Nagłówek `<regex>` nie wymaga modyfikacji istniejących nagłówków ani rozszerzeń rdzenia języka. W systemach POSIX wyrażenia regularne są też dostępne przez bibliotekę C (`<regex.h>`), ale implementacje i interfejsy różnią się od C++ `<regex>`.

#### Uzupełnienie: `<regex>` w praktyce

Biblioteka `<regex>` nie zmieniła się istotnie od C++11 — standardy C++14, C++20 i C++23 nie wprowadziły do niej nowych możliwości. Warto znać jej ograniczenia:

* implementacje `std::regex` są zwykle **wolne** (wolniejsze od wyspecjalizowanych bibliotek, takich jak RE2 czy PCRE), a przy bardzo długich danych wejściowych mogą wyczerpać stos; w kodzie krytycznym wydajnościowo często sięga się po inne rozwiązania,
* C++17 dodał flagę `std::regex_constants::multiline` (znaki `^` i `$` dopasowują granice linii),
* dla typów `char8_t`, `char16_t` i `char32_t` standard nie dostarcza cech (`regex_traits`) — biblioteka działa z `char` i `wchar_t`.

***

### Ogólnego przeznaczenia inteligentne wskaźniki (General-purpose smart pointers)

W C++03 zarządzanie pamięcią opierało się wyłącznie na ręcznym `new` i `delete`. Prowadziło to do dwóch klas błędów:

* **wyciek pamięci** — programista zapomniał wywołać `delete`,
* **użycie po zwolnieniu** — wskaźnik jest używany po tym, jak pamięć została zwolniona, lub `delete` zostało wywołane dwukrotnie.

```cpp
// C++03 — klasyczny problem
void funkcja()
{
    int* ptr = new int(42);
    if (warunek)
        return; // wyciek — delete nigdy nie zostanie wywołane
    delete ptr;
}
```

Jedynym narzędziem w C++03 był `std::auto_ptr` — miał poważną wadę: kopiowanie `auto_ptr` **przenosiło własność** (oryginał stawał się `nullptr`), co wyglądało jak kopiowanie, ale nim nie było. Prowadziło to do trudnych do wykrycia błędów.

C++11 zastępuje `auto_ptr` trzema narzędziami opartymi na zasadzie **RAII**: obiekt przejmuje własność zasobu i zwalnia go automatycznie w destruktorze — bez względu na to jak kończy się funkcja (normalnie czy przez wyjątek).

`std::auto_ptr` jest **przestarzały od C++11** i **usunięty w C++17**.

#### `std::unique_ptr` — własność wyłączna

`std::unique_ptr` reprezentuje **wyłączną własność** nad obiektem — dokładnie jeden `unique_ptr` jest właścicielem zasobu w danej chwili. Gdy `unique_ptr` wychodzi z zakresu, zasób jest automatycznie zwalniany.

```cpp
#include <memory>

void funkcja()
{
    std::unique_ptr<int> ptr = std::make_unique<int>(42); // C++14
    if (warunek)
        return; // OK — destruktor zwolni pamięć automatycznie
}
```

`unique_ptr` **nie można kopiować** — można go tylko **przenosić**, co jawnie przekazuje własność:

```cpp
std::unique_ptr<int> a = std::make_unique<int>(42);
std::unique_ptr<int> b = std::move(a); // a jest teraz nullptr, b jest właścicielem
```

Używaj `unique_ptr` jako domyślnego wyboru — jest lekki (taki sam narzut jak surowy wskaźnik) i jednoznaczny.

`unique_ptr` ma też wersję dla tablic (`std::unique_ptr<int[]>`, zwalniana przez `delete[]`) i pozwala podać własny _deleter_ (funkcję zwalniającą), co przydaje się dla zasobów innych niż pamięć:

```cpp
// Plik zostanie zamknięty automatycznie przy wyjściu z zakresu.
std::unique_ptr<std::FILE, int(*)(std::FILE*)> plik(std::fopen("dane.txt", "r"), &std::fclose);
```

***

#### `std::shared_ptr` — własność współdzielona

`std::shared_ptr` pozwala **wielu właścicielom** współdzielić ten sam obiekt. Wewnętrznie utrzymuje licznik referencji — obiekt jest zwalniany gdy ostatni `shared_ptr` do niego zostaje zniszczony.

```cpp
std::shared_ptr<int> a = std::make_shared<int>(42);
std::shared_ptr<int> b = a; // a i b współdzielą własność — licznik == 2

b.reset();                  // b rezygnuje z własności — licznik == 1
// gdy a wyjdzie z zakresu — licznik == 0, obiekt zostaje zwolniony
```

`shared_ptr` jest cięższy niż `unique_ptr` — przechowuje licznik referencji w osobnym bloku kontrolnym (przy `std::make_shared` blok i obiekt są alokowane razem), a operacje na liczniku są atomowe. Używaj go tylko gdy rzeczywiście potrzebujesz współdzielonej własności.

***

#### `std::weak_ptr` — obserwacja bez własności

`std::weak_ptr` pozwala **obserwować** obiekt zarządzany przez `shared_ptr` bez przejmowania własności i bez wpływania na licznik referencji.

Rozwiązuje problem **cyklicznych referencji** — gdy dwa obiekty trzymają `shared_ptr` do siebie nawzajem, licznik nigdy nie spada do zera i pamięć wycieknie:

```cpp
struct Wezel
{
    std::shared_ptr<Wezel> nastepny;  // silna referencja
    std::weak_ptr<Wezel> poprzedni;   // słaba — nie blokuje zwolnienia
};
```

Przed użyciem `weak_ptr` trzeba sprawdzić czy obiekt jeszcze istnieje:

```cpp
std::shared_ptr<int> wspolny = std::make_shared<int>(7);
std::weak_ptr<int> slaby = wspolny; // nie zwiększa licznika referencji

if (auto ptr = slaby.lock()) // lock() zwraca shared_ptr — pusty, jeśli obiekt został już zniszczony
{
    std::cout << *ptr;
} // ptr wyszedł z zakresu — tymczasowa własność zwolniona
```

***

#### Uzupełnienie (C++14/17)

* **C++14** — dodano `std::make_unique`. Zawsze preferuj `make_unique` i `make_shared` nad bezpośrednim `new` — są bezpieczniejsze i często wydajniejsze.
* **C++17** — `std::shared_ptr<T[]>` obsługuje tablice (zwalnia je przez `delete[]` i ma `operator[]`), podobnie jak `unique_ptr<T[]>`.

***

#### Uzupełnienie (C++20): Rozszerzenia dla inteligentnych wskaźników

**Obsługa tablic w `std::make_shared` i `std::allocate_shared`:**

```cpp
auto ptr = std::make_shared<int[]>(10);    // tablica 10 int-ów
auto ptr2 = std::make_shared<int[5]>();    // tablica 5 int-ów (rozmiar w typie)
ptr[0] = 42;
```

Przed C++20 `std::make_shared` nie obsługiwał tablic — trzeba było pisać `std::shared_ptr<int[]>(new int[10])` (C++17) albo podawać własny deleter `[](int* p) { delete[] p; }` (C++11/14).

C++20 dodaje też `std::make_unique_for_overwrite` i `std::make_shared_for_overwrite` — tworzą obiekt z **domyślną inicjalizacją** (bez zerowania wartości), co przydaje się przy dużych buforach, które i tak zaraz zostaną zapisane.

***

#### Uzupełnienie (C++20): Atomowe inteligentne wskaźniki

C++20 dodaje specjalizacje `std::atomic` dla inteligentnych wskaźników:

* `std::atomic<std::shared_ptr<T>>`
* `std::atomic<std::weak_ptr<T>>`

Przed C++20 atomowe operacje na `shared_ptr` były możliwe tylko przez wolnostojące funkcje (`std::atomic_load`, `std::atomic_store`), które były **przestarzałe i niewygodne**.

```cpp
std::atomic<std::shared_ptr<Dane>> atomowyPtr;

// Bezpieczny odczyt z dowolnego wątku
auto kopia = atomowyPtr.load();

// Bezpieczna zamiana
atomowyPtr.store(std::make_shared<Dane>(nowaWartosc));

// Porównaj i zamień (compare-exchange)
auto stary = atomowyPtr.load();
atomowyPtr.compare_exchange_strong(stary, nowyPtr);
```

Wolnostojące funkcje `std::atomic_load` i `std::atomic_store` dla `shared_ptr` zostały oznaczone jako **przestarzałe w C++20**, a w C++26 **usunięte**.

***

#### Uzupełnienie (C++20): `std::to_address`

`std::to_address(p)` (nagłówek `<memory>`) konwertuje dowolny **wskaźnikopodobny obiekt** (surowy wskaźnik, smart pointer, iterator ciągły) na surowy wskaźnik `T*`.

Przydatne przy pisaniu generycznego kodu operującego na wskaźnikach:

```cpp
#include <memory>
#include <vector>

auto up = std::make_unique<int>(42);
int* raw = std::to_address(up);         // unique_ptr → surowy wskaźnik

std::vector<int> v = {1, 2, 3};
int* vptr = std::to_address(v.begin()); // iterator ciągły → surowy wskaźnik

// Przydatność: generyczny kod działający dla obu bez .get() vs &*it
template <typename Ptr>
void funkcjaC(Ptr p)
{
    int* raw = std::to_address(p);      // działa dla unique_ptr i iteratora
    // ...
}
```

Przed C++20 uzyskanie surowego wskaźnika z różnych typów wymagało różnych metod (`.get()`, `.data()`, `&*it`) — `std::to_address` **ujednolica ten wzorzec**.

***

#### Uzupełnienie (C++23): `std::out_ptr` i `std::inout_ptr`

Funkcje z bibliotek C często zwracają zasób **przez wskaźnik wyjściowy** (`T**`). Z inteligentnym wskaźnikiem trzeba wtedy użyć surowego wskaźnika pośredniego i pamiętać o `reset()` — łatwo o wyciek. C++23 (nagłówek `<memory>`) dodaje adaptery, które robią to automatycznie:

* `std::out_ptr(wskaźnik)` — dla funkcji, która **zapisuje** nowy zasób w wskaźniku wyjściowym,
* `std::inout_ptr(wskaźnik)` — dla funkcji, która najpierw **zwalnia** dotychczasowy zasób, a potem zapisuje nowy (jak `realloc`).

```cpp
struct Polaczenie;                                  // typ nieprzezroczysty z biblioteki C

int polacz(const char* adres, Polaczenie** wynik);  // zapisuje wskaźnik w *wynik
void rozlacz(Polaczenie* polaczenie);               // zwalnia zasób

struct Rozlacznik                                   // deleter dla unique_ptr
{
    void operator()(Polaczenie* polaczenie) const
    {
        rozlacz(polaczenie);
    }
};

std::unique_ptr<Polaczenie, Rozlacznik> polaczenie;

// Przed C++23: surowy wskaźnik pośredni i ręczny reset().
Polaczenie* surowy = nullptr;

if (polacz("localhost", &surowy) == 0)
{
    polaczenie.reset(surowy);
}

// C++23: out_ptr tworzy tymczasowy obiekt konwertujący się do Polaczenie**;
// po zakończeniu wywołania sam wykonuje reset().
polacz("localhost", std::out_ptr(polaczenie));
```

#### (C++26): `std::indirect` i `std::polymorphic` — obiekty na stercie z semantyką wartości

**Problem.** Jeśli klasa ma pole, które musi leżeć na stercie (bo jego typ jest niekompletny, bo jest bardzo duży albo — w przypadku dziedziczenia — bo jego typ dynamiczny jest nieznany), zwykle używa się `std::unique_ptr`. Ma on jednak **semantykę wskaźnika**, a nie wartości: nie da się go skopiować (klasa traci automatycznie generowany konstruktor kopiujący), a `const` obiektu nie przenosi się na wskazywany obiekt. Pisanie ręcznie kopiowania „głębokiego” to nudna, błędogenna robota.

C++26 dodaje dwa opakowania (nagłówek `<memory>`), które przechowują obiekt na stercie, ale zachowują się jak **wartość**:

##### `std::indirect<T>`

Właściciel jednego obiektu typu `T` na stercie, który:

* **kopiuje się głęboko** — kopia `indirect` tworzy nowy obiekt `T` (a nie drugi wskaźnik do tego samego),
* **propaguje `const`** — przez stały `indirect` można odczytać obiekt, ale nie zmienić,
* porównuje się jak wartość (operatory `==`, `<=>` porównują zawartość) i ma `std::hash`,
* pozwala na **niekompletny typ** `T` w deklaracji pola (np. dla struktur rekurencyjnych i idiomu pimpl),
* może znaleźć się w stanie „bez wartości” (ang. _valueless_) wyłącznie po przeniesieniu.

```cpp
#include <memory>
#include <string>

int main()
{
    std::indirect<std::string> a{"ala"};         // string na stercie, ale zachowanie jak zwykłej wartości
    std::indirect<std::string> b = a;            // GŁĘBOKA KOPIA: b ma własny napis

    *b = "ola";                                   // zmienia tylko b
    // *a nadal równe "ala"

    const std::indirect<std::string>& ca = a;
    // *ca = "x";                                 // błąd kompilacji: const przenosi się na wskazywany obiekt
}
```

Tak zbudowana klasa ma poprawne konstruktory: kopiujący, przenoszący i operatory przypisania wygenerowane automatycznie — czego nie dałoby `unique_ptr`.

##### `std::polymorphic<T>`

To samo, ale dla **hierarchii z funkcjami wirtualnymi**: przechowuje obiekt klasy pochodnej od `T`, a kopiowanie kopiuje obiekt o jego **rzeczywistym typie** (czyli rozwiązuje klasyczny problem „odcięcia” przy kopiowaniu przez wskaźnik do bazy):

```cpp
struct Ksztalt
{
    virtual ~Ksztalt() = default;
    virtual double pole() const = 0;
};

struct Kolo : Ksztalt
{
    double promien;
    explicit Kolo(double r) : promien(r) {}
    double pole() const override { return 3.14159 * promien * promien; }
};

struct Kwadrat : Ksztalt
{
    double bok;
    explicit Kwadrat(double b) : bok(b) {}
    double pole() const override { return bok * bok; }
};

int main()
{
    // in_place_type<Kolo> wskazuje, jakiego typu pochodnego obiekt ma powstać
    std::polymorphic<Ksztalt> ksztalt{std::in_place_type<Kolo>, 2.0};

    std::polymorphic<Ksztalt> kopia = ksztalt;    // kopiuje obiekt typu Kolo (a nie "odcięty" Ksztalt)

    double p = kopia->pole();                      // wywołanie wirtualne — pole koła
}
```

Dzięki temu klasa zawierająca `std::polymorphic<Ksztalt>` kopiuje się poprawnie bez ręcznego pisania metody `klonuj()` (tzw. idiom _virtual clone_).

**Kiedy czego użyć:** zwykły obiekt — pole bezpośrednio; obiekt na stercie z semantyką wartości — `indirect`; to samo dla hierarchii wirtualnej — `polymorphic`; wyłączna własność bez kopiowania — `unique_ptr`; współdzielenie — `shared_ptr`. Oba typy mają wersje z alokatorem pamięciowym (`std::pmr::indirect`, `std::pmr::polymorphic`).

> **Dostępność:** GCC 16 (`-std=c++26`).

***

### Rozszerzalny mechanizm liczb losowych (Extensible random number facility)

Biblioteka standardowa C dostarczała funkcję `rand` do generowania pseudolosowych liczb, ale algorytm był całkowicie zależny od dostawcy biblioteki. C++11 wprowadza nowy, bardziej elastyczny mechanizm generowania liczb pseudolosowych.

Mechanizm C++11 dzieli się na dwie części:

* **silnik generatora** (engine) — przechowuje stan generatora i produkuje surowe pseudolosowe wartości,
* **rozkład** (distribution) — określa zakres i rozkład matematyczny wyników.

Silnik i rozkład łączy się, tworząc obiekt generatora losowego.

W odróżnieniu od `rand`, C++11 dostarcza trzy podstawowe algorytmy silników:

* `linear_congruential_engine`,
* `subtract_with_carry_engine`,
* `mersenne_twister_engine` (np. `std::mt19937`).

C++11 udostępnia też wiele standardowych rozkładów, m.in.:

* `uniform_int_distribution`,
* `uniform_real_distribution`,
* `bernoulli_distribution`,
* `binomial_distribution`,
* `geometric_distribution`,
* `negative_binomial_distribution`,
* `poisson_distribution`,
* `exponential_distribution`,
* `gamma_distribution`,
* `weibull_distribution`,
* `extreme_value_distribution`,
* `normal_distribution`,
* `lognormal_distribution`,
* `chi_squared_distribution`,
* `cauchy_distribution`,
* `fisher_f_distribution`,
* `student_t_distribution`,
* `discrete_distribution`,
* `piecewise_constant_distribution` oraz
* `piecewise_linear_distribution`.

Przykład łączenia silnika i rozkładu:

```cpp
#include <functional>
#include <random>

using std::mt19937;
using std::uniform_int_distribution;

uniform_int_distribution<int> rozklad(0, 99);
mt19937 silnik; // Mersenne twister MT19937

auto generator = std::bind(rozklad, silnik);

int losowa1 = generator();            // Wygeneruj liczbę 0..99
int losowa2 = rozklad(silnik);        // Alternatywny sposób generowania
```

> **Uwaga:** silnik skonstruowany domyślnie ma zawsze to samo ziarno, więc przy każdym uruchomieniu programu wygeneruje **tę samą** sekwencję liczb. Aby uzyskać różne sekwencje, zainicjalizuj silnik losową wartością z `std::random_device` (źródło entropii dostarczane przez system):
>
> ```cpp
> std::random_device urzadzenie;      // źródło „prawdziwej” losowości (zależne od platformy)
> std::mt19937 silnik(urzadzenie());  // ziarno pochodzi z losowej wartości
> ```
>
> Dostępne są także gotowe aliasy silników (`std::mt19937_64`, `std::minstd_rand`, `std::default_random_engine`) oraz `std::seed_seq` do inicjalizacji silnika wieloma wartościami.

> **Wskazówka praktyczna:** nowy mechanizm pozwala wybrać odpowiedni silnik i rozkład do konkretnego zastosowania (np. symulacje, gry, statystyka), zamiast polegać na jednej, nieokreślonej implementacji `rand`.

#### Uzupełnienie (C++14/17/20)

* **C++14** — `std::random_shuffle` (oparty na `rand`) oznaczono jako przestarzały (usunięty w C++17). Zastępuje go `std::shuffle` z C++11, który korzysta z silników z `<random>`:

```cpp
std::vector<int> v = { 1, 2, 3, 4, 5 };
std::shuffle(v.begin(), v.end(), silnik); // tasowanie z użyciem silnika
```

* **C++17** — dodano `std::sample`: losuje n elementów z zakresu, bez powtórzeń.
* **C++20** — pojęcie `std::uniform_random_bit_generator` (wymagania wobec silników) oraz warianty algorytmów w przestrzeni `std::ranges` (`std::ranges::shuffle`, `std::ranges::sample`).

#### Uzupełnienie (C++26): `std::philox_engine`

Do silników liczb pseudolosowych (`mt19937`, `minstd_rand` itd.) C++26 dodaje `std::philox_engine` — silnik **oparty na liczniku** (ang. _counter-based_). Zamiast zmieniać duży stan wewnętrzny, oblicza każdą wartość z licznika i klucza. Dzięki temu można **szybko przeskoczyć** do dowolnego miejsca sekwencji (`discard`), a niezależne wątki mogą łatwo dostać różne, nienakładające się strumienie liczb (każdy wątek używa innego klucza lub zakresu licznika) — co jest ważne w obliczeniach równoległych i na GPU. Predefiniowane typy to `std::philox4x32` i `std::philox4x64`:

```cpp
#include <random>

std::philox4x32 generator{12345};                       // ziarno
std::uniform_int_distribution<int> kostka{1, 6};

int rzut = kostka(generator);                           // użycie tak samo jak mt19937
generator.discard(1'000'000);                           // przeskok o milion wartości
```

Poprawiono też specyfikację `std::generate_canonical`: wynik **nigdy nie jest równy** 1,0 (poprzednie sformułowanie w skrajnych przypadkach na to pozwalało).

***

### Wrapper reference (opakowanie referencji)

**Wrapper reference (opakowanie referencji)** uzyskuje się z instancji szablonu klasy `reference_wrapper`. Opakowania referencji są podobne do zwykłych referencji języka C++ (`&`). Aby uzyskać opakowanie referencji z dowolnego obiektu, używa się funkcji szablonowej `ref` (dla referencji stałej — `cref`).

Opakowania referencji są szczególnie przydatne w funkcjach szablonowych, gdy chcemy przekazywać **referencje** do parametrów zamiast ich **kopiować**:

```cpp
#include <functional>
#include <iostream>

// Ta funkcja przyjmie referencję do parametru 'r' i ją zwiększy.
void funkcja(int& r)
{
    r++;
}

// Funkcja szablonowa.
template <class F, class P>
void g(F f, P t)
{
    f(t);
}

int main()
{
    int i = 0;

    g(funkcja, i);
    // Instancjacja: 'g<void(*)(int&), int>' (typ funkcji rozpada się do wskaźnika)
    // W efekcie 'i' nie zostanie zmodyfikowane.

    std::cout << i << std::endl; // Wyjście -> 0

    g(funkcja, std::ref(i));
    // Instancjacja: 'g<void(*)(int&), reference_wrapper<int>>'
    // W efekcie 'i' zostanie zmodyfikowane.

    std::cout << i << std::endl; // Wyjście -> 1
}
```

Ta funkcjonalność została dodana do istniejącego nagłówka `<functional>` i nie wymagała zmian w rdzeniu języka.

Najczęstsze zastosowanie to przekazywanie referencji do `std::thread`, `std::bind` i `std::async` — wszystkie one domyślnie **kopiują** argumenty:

```cpp
void zwieksz(int& x)
{
    ++x;
}

int licznik = 0;
std::thread watek(zwieksz, std::ref(licznik)); // bez std::ref ten kod się nie skompiluje
watek.join();                                   // licznik == 1
```

`reference_wrapper` pozwala też przechowywać referencje w kontenerach, np. `std::vector<std::reference_wrapper<int>>` (zwykłe referencje nie mogą być elementami kontenera).

#### Uzupełnienie (C++20)

* `std::reference_wrapper` obsługuje typy niekompletne, a jego konstruktory, konwersja oraz `std::ref` i `std::cref` są `constexpr`.
* Dodano `std::unwrap_reference` i `std::unwrap_ref_decay` — metafunkcje zamieniające `reference_wrapper<T>` na `T&` (tego samego rozpakowania używają `std::make_pair` i `std::make_tuple`).

***

### Polimorficzne wrappery dla obiektów funkcyjnych

**Polimorficzne wrappery** dla obiektów funkcyjnych działają podobnie do wskaźników na funkcje pod względem semantyki i składni, ale są mniej ściśle związane z konkretnym typem. Mogą odnosić się do **wszystkiego, co da się wywołać**:

* wskaźników na funkcje,
* wskaźników na metody składowe,
* funktorów,

o ile argumenty są zgodne z sygnaturą wrappera.

Przykład:

```cpp
#include <functional>

using std::function;
using std::plus;

// Tworzenie wrappera przy użyciu szablonu 'function'.
function<int(int, int)> funkcja;

plus<int> dodaj;
// 'plus<int>' to obiekt funkcyjny (funktor) z operatorem 'int operator()(int, int) const',
// więc można go wywołać jak funkcję: dodaj(1, 2).

funkcja = dodaj; // OK — parametry i typ zwracany są zgodne.

int a = funkcja(1, 2);

// UWAGA: jeśli wrapper 'funkcja' nie odnosi się do żadnej funkcji,
// rzucany jest wyjątek 'std::bad_function_call'.

function<bool(short, short)> funkcja2;

if (!funkcja2)
{
    // Prawda, ponieważ 'funkcja2' nie została jeszcze przypisana.

    bool adjacent(long x, long y);
    funkcja2 = &adjacent; // OK — parametry i typ zwracany są konwertowalne.

    struct Test
    {
        bool operator()(short x, short y);
    };

    Test obiekt;

    // 'std::ref' zwraca wrapper dla obiektu 'obiekt' (jego operator()).
    funkcja = std::ref(obiekt);
}

funkcja = funkcja2; // OK — parametry i typy zwracane są konwertowalne.
```

Szablonowa klasa `function` została zdefiniowana w nagłówku `<functional>` bez potrzeby zmiany języka.

#### Uzupełnienie (C++17/20/23/26)

**C++17**

* Dodano dedukcję argumentów szablonu klasy: `std::function f = funkcja;` (typ jest wyznaczany z sygnatury).
* Usunięto konstruktory przyjmujące alokator (`std::allocator_arg`).
* Dodano `std::not_fn` — negację obiektu wywoływalnego (zastępuje `std::not1` i `std::not2`).

**C++20**

* `std::bind_front` — lżejsza alternatywa dla `std::bind`; wiąże początkowe argumenty:

```cpp
auto dodajDziesiec = std::bind_front(std::plus<int>(), 10);
int wynik = dodajDziesiec(5); // 15
```

**C++23**

* `std::move_only_function` — jak `std::function`, ale przechowuje także obiekty **tylko do przenoszenia** (np. lambdy przechwytujące `std::unique_ptr`) i obsługuje kwalifikatory `const`, `noexcept` oraz referencyjne. Zwykły `std::function` wymaga, by obiekt wywoływalny był kopiowalny.
* `std::bind_back` — odpowiednik `bind_front` wiążący końcowe argumenty.

**C++26**

* `std::copyable_function` i `std::function_ref` — patrz sekcja „(C++26): `std::function_ref` i `std::copyable_function`” poniżej.

#### (C++26): `std::function_ref` i `std::copyable_function`

##### `std::function_ref` — niewłaścicielski widok na funkcję

`std::function` i `std::move_only_function` **przechowują** kopię obiektu wywoływalnego (a więc mogą alokować pamięć i kopiować lambdę). Gdy funkcja tylko **przyjmuje** wywołanie jako parametr i wywołuje je od razu (jak algorytmy), takie przechowywanie jest zbędnym kosztem. `std::function_ref` (nagłówek `<functional>`) to lekka referencja na obiekt wywoływalny — analogicznie do tego, jak `std::string_view` jest widokiem na napis, a nie jego kopią:

```cpp
#include <functional>
#include <vector>

// Przyjmuje dowolną funkcję wywoływaną z int. function_ref nie alokuje i nie kopiuje lambdy.
void dla_kazdego(const std::vector<int>& dane, std::function_ref<void(int)> akcja)
{
    for (int x : dane)
    {
        akcja(x);
    }
}

int main()
{
    std::vector<int> dane = {1, 2, 3};
    int suma = 0;

    dla_kazdego(dane, [&suma](int x) { suma += x; });   // lambda żyje do końca całego wyrażenia — wystarczy
}
```

Cechy:

* obiekt jest trywialnie kopiowalny i ma rozmiar dwóch wskaźników,
* można podać też `noexcept` i `const` w sygnaturze: `std::function_ref<int(int) const noexcept>`,
* do funkcji składowych lub funkcji znanych w czasie kompilacji służy `std::cw<&Klasa::metoda>` (patrz `std::constant_wrapper` w sekcji „drobne rozszerzenia biblioteki”); obiekt, na rzecz którego wywoła się funkcję, podaje się jako drugi argument: `std::function_ref<int()> f(std::cw<&Klasa::metoda>, obiekt);`.

> **Uwaga — życie obiektu:** `function_ref` **nie przedłuża** życia obiektu wywoływalnego. Dobrze nadaje się na **parametr funkcji**, ale nie do zapisania w polu klasy ani zwrócenia z funkcji, jeśli wskazuje na tymczasową lambdę — referencja zawisłaby i wywołanie byłoby niezdefiniowanym zachowaniem. Do przechowywania służy `std::copyable_function` lub `std::move_only_function`.

##### `std::copyable_function` — następca `std::function`

`std::copyable_function` (nagłówek `<functional>`) to „poprawiony `std::function`” zbudowany według tych samych zasad co `std::move_only_function` z C++23:

* poprawnie obsługuje `const`, `noexcept` i kwalifikatory referencji w sygnaturze: `std::copyable_function<int(int) const>`,
* wywołanie pustego obiektu to niezdefiniowane zachowanie (a nie wyjątek), co upraszcza i przyspiesza kod,
* nie ma `target_type()` i `target()` (bez RTTI),
* jest **kopiowalny**, więc zastępuje `std::function` w nowym kodzie (wymaga kopiowalnej lambdy, w odróżnieniu od `move_only_function`).

Wybór: tylko wywołać natychmiast — `function_ref`; przechować i kopiować — `copyable_function`; przechować tylko jedną sztukę (lambda z `unique_ptr`) — `move_only_function`.

> **Dostępność:** GCC 16 (`-std=c++26`).

***

### Cechy typów (type traits) do metaprogramowania

**Metaprogramowanie** polega na tworzeniu programu, który tworzy lub modyfikuje inny program (albo samego siebie). W C++ wiele tego typu operacji wykonuje się **w czasie kompilacji** za pomocą szablonów.

Komitet standaryzacyjny wprowadził bibliotekę ułatwiającą metaprogramowanie kompilacyjne — zestaw **cech typów (type traits)** dostępny w nagłówku `<type_traits>`.

Przykład metaprogramu w C++03: rekurencyjne obliczanie potęgi całkowitej przy użyciu szablonów:

```cpp
template <int B, int N>
struct Potega
{
    // rekurencyjne wywołanie i rekombinacja
    enum
    {
        WARTOSC = B * Potega<B, N - 1>::WARTOSC
    };
};

template <int B>
struct Potega<B, 0>
{
    // warunek zakończenia: N == 0
    enum
    {
        WARTOSC = 1
    };
};

int wynik = Potega<3, 4>::WARTOSC;
```

Wiele algorytmów działa na różnych typach danych; szablony wspierają programowanie generyczne, ale często algorytm potrzebuje informacji o typie użytym w instancjacji. Taką informację dostarczają **cechy typów (type traits)** — metafunkcje i struktury, które:

* identyfikują kategorię typu lub jego właściwości,
* umożliwiają transformacje typów,
* pozwalają podejmować decyzje w czasie kompilacji.

Przykład użycia cech typów do wyboru implementacji:

```cpp
#include <type_traits>

using std::is_floating_point;
using std::is_integral;

// Pierwszy sposób działania.
template <bool B>
struct Algorytm
{
    template <class T1, class T2>
    static int wykonaj(T1& a, T2& b)
    {
        // ...
    }
};

// Drugi sposób działania (specjalizacja dla true).
template <>
struct Algorytm<true>
{
    template <class T1, class T2>
    static int wykonaj(T1 a, T2 b)
    {
        // ...
    }
};

// Instancjacja 'opracuj' automatycznie wybierze właściwy sposób działania.
template <class T1, class T2>
int opracuj(T1 a, T2 b)
{
    // Użyj drugiego sposobu tylko jeśli 'T1' jest całkowity, a 'T2' jest zmiennoprzecinkowy.
    return Algorytm<is_integral<T1>::value && is_floating_point<T2>::value>::wykonaj(a, b);
}
```

Dzięki cechom typów można też wykonywać **transformacje typów** (np. usuwanie `const`, dodawanie referencji), co jest niezbędne w zaawansowanych szablonach, gdzie `static_cast` i `const_cast` są niewystarczające.

**Uwaga praktyczna:** metaprogramowanie daje eleganckie i zwarte rozwiązania, ale debugowanie błędów kompilacji może być trudne — komunikaty kompilatora bywają długie i nieintuicyjne.

#### Uzupełnienie (C++14/17/20/23)

**C++14**

* Dodano wiele nowych traitsów, m.in. `std::is_final`, `std::is_null_pointer`.
* Wprowadzono aliasy `_t`, np. `std::remove_const_t<T>` (zamiast `typename std::remove_const<T>::type`) — ogromne uproszczenie metaprogramowania.

**C++17**

* Dodano zmienne szablonowe `_v`, np. `std::is_integral_v<T>` (zamiast `std::is_integral<T>::value`), alias `std::bool_constant` oraz m.in. `std::is_aggregate`.
* Dodano `std::void_t`, kluczowy element nowoczesnego SFINAE.
* Dodano `std::is_invocable`, `std::invoke_result`, `std::is_swappable`, `std::is_nothrow_swappable`.
* Dodano **logiczne cechy typów**: `std::conjunction<T...>`, `std::disjunction<T...>`, `std::negation<T>` — pozwalają łączyć warunki na typach operatorami logicznymi bez ręcznego pisania zagnieżdżonych szablonów:

```cpp
  // Czy wszystkie typy są całkowite?
  static_assert(std::conjunction_v<std::is_integral<int>,
                                   std::is_integral<long>>);

  // Czy któryś typ jest wskaźnikiem?
  static_assert(std::disjunction_v<std::is_pointer<int*>,
                                   std::is_pointer<int>>);
```

`conjunction` i `disjunction` są **leniwe** — przestają sprawdzać kolejne typy gdy wynik jest już znany (short-circuit evaluation w czasie kompilacji).

**C++20**

* Wprowadzenie **konceptów** (`std::integral`, `std::floating_point`, `std::regular`…) — w praktyce zastępują wiele klasycznych traitsów.
* Dodano `std::type_identity` i `std::remove_cvref_t`.
* Dodano m.in. `std::is_bounded_array`, `std::is_unbounded_array`, `std::is_nothrow_convertible`, `std::common_reference` i `std::unwrap_reference`.
* `std::is_constant_evaluated()` pozwala sprawdzić, czy kod jest właśnie wykonywany w czasie kompilacji.

**C++23**

* Dodano `std::is_scoped_enum` (czy typ jest wyliczeniem z zakresem, `enum class`), `std::is_implicit_lifetime` oraz `std::reference_constructs_from_temporary` i `std::reference_converts_from_temporary` (wykrywają związanie referencji z obiektem tymczasowym).
* `std::aligned_storage` i `std::aligned_union` oznaczono jako przestarzałe (patrz sekcja o wyrównaniu).

***

### Jednolita metoda wyznaczania typu zwracanego obiektów funkcyjnych

Określenie typu zwracanego funkcji szablonowej w czasie kompilacji bywa nieintuicyjne, zwłaszcza gdy typ zwracany zależy od parametrów. Przykład:

```cpp
struct Jasny
{
    // Typ parametru jest równy typowi zwracanemu.
    int operator()(int) const;
    double operator()(double) const;
};

template <class Obj>
class Kalkulator
{
private:
    Obj element;
public:
    template <class Arg>
    Arg operator()(Arg& a) const
    {
        return element(a);
    }
};
```

Dla `Kalkulator<Jasny>` zwracany typ będzie zgodny z typem parametru `Arg`. Jednak dla klasy `Zdezorientowany`:

```cpp
struct Zdezorientowany
{
    // Typ parametru nie jest równy typowi zwracanemu.
    double operator()(int) const;
    int operator()(double) const;
};
```

Instancjacja `Kalkulator<Zdezorientowany>` może prowadzić do niejednoznaczności i konwersji między `int` i `double`, co skutkuje ostrzeżeniami lub błędami.

TR1 wprowadziło, a C++11 przyjęło, szablonową metafunkcję **`std::result_of`**, która pozwala wyznaczyć typ zwracany wywołania obiektu funkcyjnego. Przykład użycia w poprawionej wersji `Kalkulator`:

```cpp
#include <type_traits>

using std::result_of;

template <class Obj>
class KalkulatorVer2
{
private:
    Obj element;
public:
    template <class Arg>
    typename result_of<Obj(Arg)>::type operator()(Arg& a) const
    {
        return element(a);
    }
};
```

W ten sposób `KalkulatorVer2<Zdezorientowany>` nie wymaga konwersji ani nie generuje ostrzeżeń.

Różnica względem wersji TR1 polega na tym, że TR1 dopuszczał implementacje, które nie były w stanie określić typu wyniku w pewnych przypadkach. Dzięki wprowadzeniu `decltype` w C++11, wersja `std::result_of` w C++11 **musi** wyznaczać typ wyniku we wszystkich przypadkach.

#### Uzupełnienie (C++14/17/20)

**C++14**

* Dodano alias `std::result_of_t<T>`.
* Dzięki dedukcji typu zwracanego (`auto`, `decltype(auto)`) wiele zastosowań `result_of` stało się zbędnych:

```cpp
template <class Arg>
decltype(auto) operator()(Arg& a) const
{
    return element(a); // typ zwracany jest dedukowany z wyrażenia
}
```

**C++17**

* `std::result_of` zostało oznaczone jako **przestarzałe**.
* Zastępuje je **`std::invoke_result`** i alias `std::invoke_result_t`:

```cpp
#include <type_traits>

int podwoj(int x)
{
    return 2 * x;
}

// Typ zwracany wywołania podwoj(int) — czyli int.
using Wynik = std::invoke_result_t<decltype(&podwoj), int>;
static_assert(std::is_same_v<Wynik, int>);
```

**C++20**

* `std::result_of` zostało **usunięte**.
* Jedynym poprawnym sposobem określania typu zwracanego jest `std::invoke_result_t`.

***

## Ulepszona zgodność z C

Standard **C++11** wprowadził zestaw zmian mających na celu poprawę zgodności z językiem **C99**.

### C++11

#### Preprocesor

* makra wariadyczne (_variadic macros_),
* łączenie sąsiednich literałów łańcuchowych (wąskich i szerokich),
* funkcja `_Pragma()` — odpowiednik `#pragma`.

***

#### Typy i makra

* `long long` — typ całkowity gwarantowany co najmniej na 64 bity,
* `__func__` — predefiniowany identyfikator (nie makro) zawierający nazwę bieżącej funkcji, tak jakby w funkcji zadeklarowano `static const char __func__[] = "nazwa";`.

***

#### Nagłówki

* `cstdbool` (odpowiednik `stdbool.h`),
* `cstdint` (odpowiednik `stdint.h`),
* `cinttypes` (odpowiednik `inttypes.h`).

> **Uwaga:** `<cstdbool>` (podobnie jak `<cstdalign>`, `<ccomplex>` i `<ctgmath>`) nie wnosi w C++ niczego nowego i został usunięty w C++20 (patrz sekcja o funkcjach usuniętych).

***

### C++17

#### Preprocesor

* `__has_include(<nagłówek>)` (C++17) — pozwala sprawdzić w preprocesie, czy dany nagłówek jest dostępny:

```cpp
  #if __has_include(<optional>)
  #  include <optional>
  #else
  #  include "my_optional.h"
  #endif
```

Przydatne przy pisaniu kodu przenośnego między kompilatorami i standardami.

***

### C++23

C++23 przybliża preprocesor i składnię języka do standardu **C23**.

#### Preprocesor

* `#elifdef` i `#elifndef` — skrócone formy `#elif defined(...)` oraz `#elif !defined(...)`:

```cpp
#ifdef SYSTEM_LINUX
    // kod dla Linuksa
#elifdef SYSTEM_WINDOWS
    // kod dla Windows (wcześniej: #elif defined(SYSTEM_WINDOWS))
#else
    // pozostałe systemy
#endif
```

* `#warning` — dyrektywa wypisująca ostrzeżenie podczas kompilacji (do tej pory była rozszerzeniem większości kompilatorów, a w C++23 jest częścią standardu):

```cpp
#warning "Ta funkcja będzie usunięta w następnej wersji"
```

#### Składnia

* **Etykieta na końcu bloku** — etykieta może stać bezpośrednio przed klamrą zamykającą blok, bez pustej instrukcji `;`:

```cpp
void f()
{
    // ...
    koniec:   // C++23: poprawne; wcześniej wymagane było "koniec: ;"
}
```

#### Nagłówki

* `<stdatomic.h>` — nagłówek zgodny z C, a w nim makro `_Atomic(T)`, które w C++ oznacza `std::atomic<T>`. Pozwala dzielić kod między C a C++ (nagłówki wspólne dla obu języków).

***

### C++20

#### Preprocesor

* `__VA_OPT__(treść)` — w makrach wariadycznych treść jest wstawiana tylko wtedy, gdy lista `__VA_ARGS__` nie jest pusta. Rozwiązuje to problem „zbędnego przecinka” przy wywołaniu makra bez dodatkowych argumentów:

```cpp
#define LOGUJ(format, ...) std::printf(format __VA_OPT__(,) __VA_ARGS__)

LOGUJ("start\n");           // std::printf("start\n")           — bez zbędnego przecinka
LOGUJ("wartosc: %d\n", 5);  // std::printf("wartosc: %d\n", 5)
```

* `__has_cpp_attribute(nazwa)` — sprawdza w preprocesorze, czy kompilator zna dany atrybut (analogicznie do `__has_include` z C++17).

***

### C++14

C++14 nie wprowadził zmian w tej sekcji.

### C++26

C++26 dodaje dwa kolejne nagłówki z C23:

* `<stdbit.h>` — funkcje bitowe w stylu C (`stdc_count_ones`, `stdc_leading_zeros`, `stdc_bit_width` itd.). Odpowiednikami w C++ są funkcje z `<bit>` (C++20: `std::popcount`, `std::countl_zero`, `std::bit_width`); nowy nagłówek służy do tego, żeby ten sam kod mógł być kompilowany jako C i C++:

```cpp
#include <stdbit.h>

unsigned ile = stdc_count_ones(0xFFu);      // 8 — liczba jedynek w liczbie
```

* `<stdckdint.h>` — **arytmetyka ze sprawdzaniem przepełnienia**: `ckd_add`, `ckd_sub` i `ckd_mul` zapisują wynik do zmiennej i zwracają `true`, jeśli doszło do przepełnienia:

```cpp
#include <stdckdint.h>

int wynik;
bool przepelnienie = ckd_add(&wynik, 2147483647, 1);   // true — wynik nie mieści się w int

if (przepelnienie)
{
    // obsłuż błąd zamiast polegać na niezdefiniowanym zachowaniu przy przepełnieniu ze znakiem
}
```

Funkcje działają dla dowolnych typów całkowitych, także mieszanych (np. dodanie `unsigned` do `int` z zapisem do `long`).

***

## Funkcje usunięte lub oznaczone jako przestarzałe (C++11 → C++26)

Ta sekcja w C++11 obejmowała elementy oznaczone jako **przestarzałe (deprecated)** lub **usunięte**. Nowsze standardy — szczególnie **C++17** — kontynuowały proces usuwania tych elementów, a **C++20** wprowadził ponownie `export`, ale w zupełnie innym znaczeniu (moduły).

Poniżej znajduje się uporządkowana lista zmian, z zaznaczeniem ewolucji w kolejnych standardach.

### C++11

* Termin **sequence point** został usunięty i zastąpiony precyzyjnym określeniem relacji między operacjami: _sequenced before_, _unsequenced_, _indeterminately sequenced_.

* Słowo kluczowe `export` oraz mechanizm eksportowanych szablonów zostały usunięte. Pozostało zarezerwowane (powróci dopiero w C++20, ale w innym znaczeniu — moduły).

* Dynamiczne specyfikacje wyjątków (`throw(...)`) zostały oznaczone jako przestarzałe. Zastępuje je **`noexcept`**.

* `std::auto_ptr` zostało oznaczone jako przestarzałe — zastępuje je `std::unique_ptr`.

* Klasy bazowe dla obiektów funkcyjnych (`std::unary_function`, `std::binary_function`), adaptery wskaźników (`ptr_fun`, `mem_fun`, `mem_fun_ref`) oraz bindery (`bind1st`, `bind2nd`) zostały oznaczone jako przestarzałe.

* Słowo kluczowe `register` zostało oznaczone jako przestarzałe.

***

### C++14

C++14 nie zmienił statusu żadnej pozycji z C++11, ale:

* oznaczył jako przestarzałą funkcję `std::random_shuffle` (zastępuje ją `std::shuffle` z C++11; usunięta w C++17),
* usunął z biblioteki niebezpieczną funkcję `gets` z `<cstdio>` (nie kontroluje długości bufora; usunięto ją też z C11).

***

### C++17 (usunięcia elementów przestarzałych)

C++17 usuwa większość elementów oznaczonych jako przestarzałe w C++11:

* Dynamiczne specyfikacje wyjątków (`throw(Typ)`) — **usunięte** z języka. Pusta specyfikacja `throw()` została jeszcze jako przestarzały synonim `noexcept(true)` — usunięto ją dopiero w C++20.

* `std::auto_ptr` — **usunięte**.

* `std::unary_function`, `std::binary_function` — **usunięte**.

* Adaptery wskaźników (`ptr_fun`, `mem_fun`, `mem_fun_ref`) — **usunięte**.

* Bindery (`bind1st`, `bind2nd`) — **usunięte**.

* Słowo kluczowe `register` — **usunięte** jako specyfikator klasy przechowywania.

* **Trygrafy** — trzyznakowe sekwencje zastępujące znaki niedostępne na niektórych klawiaturach (np. `??=` zamiast `#`, `??(` zamiast `[`) — zostały **usunięte**. Były dziedzictwem standardu ISO 646 i praktycznie nieużywane we współczesnym kodzie. Kompilatory już od dawna obsługiwały je opcjonalnie.

* `std::random_shuffle` — **usunięte** (zastępuje je `std::shuffle`).

* `std::unexpected`, `std::set_unexpected` i `std::get_unexpected` — **usunięte** razem z dynamicznymi specyfikacjami wyjątków.

* Operator `++` dla typu `bool` — **usunięty** (w C++03 zapis `bool b = false; ++b;` był dozwolony).

* Konstruktory `std::function` przyjmujące alokator — **usunięte**.

W C++17 oznaczono też jako **przestarzałe** m.in.: `std::iterator` (klasę bazową dla iteratorów), `std::uncaught_exception`, `std::result_of`, `std::is_literal_type`, `std::shared_ptr::unique()`, `std::get_temporary_buffer`, nagłówek `<codecvt>` (z `std::wstring_convert`) oraz nagłówki `<ccomplex>`, `<cstdalign>`, `<cstdbool>` i `<ctgmath>`.

***

### C++20

* Słowo kluczowe `export` zostało **przywrócone**, ale wyłącznie jako element **modułów**. Nie ma żadnego związku z eksportowanymi szablonami z C++98/03.

* Większość zastosowań słowa kluczowego **`volatile`** została oznaczona jako **przestarzała**. Dotyczy to m.in.:

  * złożonych wyrażeń z `volatile` (`v++`, `--v`; w C++20 także przypisania złożone, np. `v += 1` — zamiast tego `v = v + 1`),
  * parametrów funkcji i typów zwracanych oznaczonych `volatile`,
  * wiązań strukturalnych oznaczonych `volatile`.

  `volatile` pozostaje w pełni dozwolony dla zmiennych (także lokalnych i składowych) oraz zwykłych odczytów i zapisów (`v = 1;`, `x = v;`) — głównie dla kodu niskopoziomowego (rejestry sprzętowe, sygnały). W praktyce do synchronizacji wątków zawsze należy używać `std::atomic`, a nie `volatile`.

  W C++23 wycofano deprecjację złożonych przypisań **bitowych** (`|=`, `&=`, `^=`), ponieważ są powszechne w kodzie obsługującym rejestry sprzętowe. `++`, `--` oraz pozostałe przypisania złożone (np. `+=`) nadal są przestarzałe.

* **Usunięte nagłówki** `<ccomplex>`, `<ciso646>`, `<cstdalign>`, `<cstdbool>` i `<ctgmath>`. Były to „puste” nagłówki, które nie wnosiły nic własnego: w C++ słowa `and`, `or`, `bool` czy `alignas` są wbudowanymi słowami kluczowymi, a `<ccomplex>` i `<ctgmath>` jedynie dołączały `<complex>` oraz `<cmath>`.

* **Pusta specyfikacja wyjątków `throw()`** — usunięta (w C++17 była już przestarzała, ale jeszcze dozwolona jako synonim `noexcept(true)`). Należy używać `noexcept`.

* **Usunięte elementy biblioteki** (przestarzałe od C++17):

  * `std::uncaught_exception` — zamiast tego `std::uncaught_exceptions`,
  * `std::raw_storage_iterator`,
  * `std::is_literal_type` (oraz `std::is_literal_type_v`),
  * `std::result_of` — zamiast tego `std::invoke_result`,
  * `std::get_temporary_buffer` i `std::return_temporary_buffer`,
  * `std::shared_ptr::unique()`,
  * składowe `std::allocator`: `address`, `construct`, `destroy`, `max_size`.

* **Niejawne przechwytywanie `this` przez `[=]`** w lambdach — przestarzałe; należy pisać jawnie `[=, this]` lub `[=, *this]`.

* **`std::is_pod`** (oraz `std::is_pod_v`) — przestarzałe; zamiast tego `std::is_trivial` i `std::is_standard_layout`.

* **Porównania i arytmetyka na różnych typach wyliczeniowych** (np. `Kolor::Czerwony == Rozmiar::Maly` albo `kolor + rozmiar`) — przestarzałe (**usunięte w C++26**).

* **`std::rel_ops`** — przestarzałe; zastępuje je `operator<=>`.

* **Przecinek w indeksowaniu** — wyrażenie `a[b, c]` (operator przecinek wewnątrz nawiasów kwadratowych) zostało oznaczone jako **przestarzałe**. W C++23 ten zapis zyskuje nowe znaczenie (wielowymiarowy `operator[]`).

***

### C++23

C++23 przynosi niewiele nowych usunięć, za to porządkuje kilka starych deprecjacji.

**Usunięte:**

* wsparcie dla garbage collectora (`std::declare_reachable`, `std::get_pointer_safety` i pokrewne — patrz sekcja „Pozwolenie na implementacje z automatycznym zbieraniem śmieci”),
* **łączenie literałów napisowych o różnych kodowaniach** (np. `L"a" u"b"`) — takie mieszane łączenie było dotąd warunkowo wspierane i zostało usunięte,
* **niekodowalne i wieloznakowe literały szerokie** (np. szeroki literał znakowy zawierający kilka znaków albo znak, którego nie da się zapisać w `wchar_t`).

**Przestarzałe:**

* `std::aligned_storage` i `std::aligned_union` — zamiast nich `alignas` + `std::byte`,
* `std::float_denorm_style`, `std::numeric_limits<T>::has_denorm` i `std::numeric_limits<T>::has_denorm_loss`.

**Wycofane deprecjacje (elementy, które przestały być przestarzałe):**

* **przecinek w indeksowaniu** — zapis `a[b, c]` nie jest już przestarzałym operatorem przecinka, tylko listą argumentów wielowymiarowego `operator[]`; dawne znaczenie wymaga dodatkowych nawiasów: `a[(b, c)]`,
* **złożone przypisania bitowe na `volatile`** (`|=`, `&=`, `^=`) — przestały być przestarzałe, ponieważ są powszechne w kodzie obsługującym rejestry sprzętowe,
* **nagłówki biblioteki C w formie `.h`** (np. `<stdlib.h>`) — przestały być traktowane jako przestarzałe.

> **Uwaga:** specyfikacja techniczna Concurrency TS 2 (rozszerzenia dla programowania współbieżnego) została opublikowana osobno jako ISO/IEC TS 9922:2024 i **nie jest** częścią standardu C++23.

***

### C++26

**Usunięte:**

* **Arytmetyczne konwersje na różnych typach wyliczeniowych** — porównania (`==`, `<` itp.), działania arytmetyczne i warunkowy operator `?:` na dwóch różnych wyliczeniach (w tym `enum` bez zakresu) oraz na wyliczeniu i typie zmiennoprzecinkowym — były przestarzałe od C++20 i zostały **usunięte** (P2864),

* **Porównania tablic** (`tablica1 == tablica2` dla tablic C-stylowych), przestarzałe od C++20 — **usunięte** (P2865). Porównywane były adresy pierwszych elementów, nie zawartość; zamiast tego użyj `std::equal`, `std::ranges::equal` albo `std::array`,

* atrybut **`[[carries_dependency]]`** — usunięty (patrz sekcja „Atrybuty”),

* **Elementy biblioteki:**

  * `std::allocator::is_always_equal`, przestarzały od C++20 — usunięty (odpowiedni element mają `std::allocator_traits`),
  * wersja bezargumentowa `std::basic_string::reserve()`, przestarzała od C++20 — usunięta (aby zwolnić nadmiar pamięci, użyj `shrink_to_fit()`),
  * **aspekty konwersji znaków z `<codecvt>`** (`std::codecvt_utf8` i pokrewne), przestarzałe od C++17 — usunięte,
  * **`std::wstring_convert`** oraz `std::wbuffer_convert`, przestarzałe od C++17 — usunięte,
  * **strumienie oparte na tablicach znaków** `<strstream>` (`std::strstream`, `std::istrstream`, `std::ostrstream`), przestarzałe od C++98 — usunięte; użyj `std::ostringstream` lub `<spanstream>` z C++23,
  * **funkcje atomowe dla `std::shared_ptr`** (`std::atomic_load(&sp)`, `std::atomic_store(&sp, …)` itd.), przestarzałe od C++20 — usunięte; zamiast nich `std::atomic<std::shared_ptr<T>>`,
  * `std::strtok` z listy funkcji wolnostojących (freestanding).

**Przestarzałe:**

* **`std::memory_order_consume`** oraz **`std::kill_dependency`** — kolejność `consume` nigdy nie została zaimplementowana zgodnie ze standardem (kompilatory traktują ją jak `acquire`); użyj `memory_order_acquire`,
* **zapis wielokropka bez przecinka w funkcjach wariadycznych w stylu C** — `void f(int a...)` zamiast `void f(int a, ...)`; forma bez przecinka jest przestarzała (P3176),
* **`std::is_trivial`** i `std::is_trivial_v` — przestarzałe; pojęcie „typu trywialnego” jest zbyt szerokie, użyj cech `std::is_trivially_*` pasujących do potrzeby.

**Wycofane deprecjacje (elementy, które przestały być przestarzałe):**

* `std::pmr::polymorphic_allocator::destroy` — przestało być przestarzałe.

> **Zapowiedź C++29:** komitet zatwierdził już zapis literałów ósemkowych z przedrostkiem `0o` (np. `0o755`); zapis z samym zerem na początku (`0755`) ma być wtedy przestarzały.
