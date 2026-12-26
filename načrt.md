# VSEBINA
Napisal bom program v jeziku C++, ki bo omogočal enosmerni prenos datotek med dvema
ali več računalniki, kjer je eden strežnik in ostali so odjemalci. Uporabnik bo lahko skozi ukazno vrstico napisal ukaz za izpis datotek,
ki so na voljo za prenos, ali pa prenos datoteke na njegov računalnik. Program bo
samo en, z ukanzim argumentom se bo izbralo ali program deluje v vlogi strežnika ali
odjemalca. Najprej se bo zagnal strežnik, nato odjemalec, ki bo kot ukazni argument
zahteval tudi IP naslov strežnika. Odjemalec se bo na strežnik povezal z uporabo
"socketov" iz knjižnice socket.h, to omeji rabo programa na UNIX operacijske sisteme.


# RABA
Najprej se zažene program na računalniku, ki bo v vlogi strežnika z ustreznim ukaznim
argumentom, nato uporabnik zažene program na svojem računalniku z IP naslovom strežnika
kot ukazni argument. Ko se povezava vzpostavi lahko uporabnik prosto piše ukaze v ukazno
vrstico, lahko bo izpisal datoteke, ki so na voljo na strežniku in lahko jih bo tudi
prenesel, ob koncu lahko uporabnik z ukazom konča program na svoji strani.

# TESTIRANJE
Uporabil bom odprtokodni projekt "unkernel" (https://github.com/pithings/unkernel),
ki je podoben virtualki, stem da je samo jedro operacijskega sistema (v tem primeru
Alpine Linux) prevedeno v WebAssembly, kar omogoča da je sistem veliko manjši (manj
kot 10MB). Z tem projektom lahko ustvarim dve virtualki, ki ju bom uporabil kot
strežnik in odjemalec, brez da bi potreboval dva fizična računalnika za testiranje
