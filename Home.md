Prosty model sztucznego neuronu liniowego ADALINE. 
Implementację testowałem dla rozpoznawania kilku wariantów litery "A" w najprostszym systemie alfanumerycznym (plik main.cpp).

# Cechy:

-losowa inicjacja wag początkowych

-funkcje aktywacji: step, sigmoid, reLU

-rodzaj treningu: nadzorowany, dynamiczny

-użyta metoda treningu: stochastyczny spadek gradientu (uogólniona reguła DELTA)

-minimalizacja zjawiska "catastrophic interference" dla dynamicznego, seryjnego uczenia neuronu (prosta implementacja pamięci skojarzeniowej)
