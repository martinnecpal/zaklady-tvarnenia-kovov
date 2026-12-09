---
lang: sk-SK
kapitola: 10.3.1
---

### Napätia a sily v kužeľovej časti prievlaku

<figure><img src="../../.gitbook/assets/traj_norm_nap.jpg" alt=""><figcaption></figcaption></figure>
<p align="center">Obr. 269. Trajektórie normálových napätí v kužeľovej časti prievlaku</p>

Na elementárnej dotykovej ploche pôsobí elementárny normálový tlak $$dN$$, ktorý je súčinom normálového napätia $$\sigma_n$$ a plochy $$dU$$:

$$
dN=\sigma_n \cdot dU
\tag{10.3}
$$

Tento tlak vyvolá elementárnu treciu silu $$dT$$:

$$
dT=\mu \cdot dN = \mu \cdot \sigma_n \cdot dU
\tag{10.4}
$$

Výslednica týchto síl $$dR$$ zviera s normálou k ploche $$dU$$ uhol trenia $$\beta$$ a má veľkosť danú rovnicou (obr. 269):

$$
dR=\sqrt{dN^2+dT^2}=dN \cdot \sqrt{1+\mu^2}=\sigma_n \cdot dU \cdot \sqrt{1+\mu^2}
\tag{10.5}
$$

Výslednica spadá do smeru $$III-III$$ radiálneho napätia $$\sigma_r$$. Je to dotyčnica k ortogonálnej trajektórii hlavného radiálneho napätia v bode $$M$$. Priamka $$II-II$$, ktorá je k nej kolmá, je dotyčnicou k trajektórii pozdĺžnych napätí vychádzajúcej z bodu $$M$$.
Hlavné normálové napätie $$\sigma_r$$ sa stanoví ako podiel elementárnej sily $$dR$$ a priemetu elementárnej plôšky $$dU$$ do smeru kolmého na $$dR$$:

$$
\sigma_r=\frac{dR}{dU \cdot \cos{\beta}}=\sigma_n \cdot \frac{dU \cdot \sqrt{1+\mu^2}}{dU \cdot \cos{\beta}}=\sigma_n \cdot \frac{\sqrt{1+\tan^2{\beta}}}{\cos{\beta}}
\tag{10.6}
$$

Po úprave vychádza tento vzťah:

$$
\sigma_r=\frac{\sigma_n}{\cos^2{\beta}}
\tag{10.7}
$$

S prihliadnutím k rovnici (10.2) vychádza táto závislosť:

$$
\sigma_1+\frac{\sigma_n}{\cos^2{\beta}}=\sigma_K
\tag{10.8}
$$


Pri výpočte výslednice pozdĺžnych napätí v ľubovoľnom priečnom reze $$MN$$ pásma deformácie vychádzame z elementárnej sily $$dP$$, ktorá pôsobí na element plochy guľového vrchlíku, ktorého obrysom v pozdĺžnom reze je trajektória  $$MN$$ radiálnych napätí $$\sigma_r$$ (obr. 270). Na ploche $$dU$$ v bode $$A$$ pôsobí pozdĺžne napätie $$\sigma_1$$:

<figure><img src="../../.gitbook/assets/napatia_priec_prierez.png" alt=""><figcaption></figcaption></figure>
<p align="center">Obr. 270. Pozdĺžne napätia v priečnom priereze pásma deformácie</p>

$$
dP=\sigma_1 \cdot dU
\tag{10.9}
$$

Priemet tejto sily do vodorovného smeru

$$
dX=dP \cdot \cos\beta_A=\sigma_1 \cdot dU \cdot \cos\beta_A
\tag{10.10}
$$

Výsledná vodorovná sila, vyvolaná pozdĺžnymi napätiami:
$$
X=\sum{dX}=\sum{\sigma_1} \cdot dU \cdot \cos{\beta_A}
\tag{10.11}
$$

Pozdĺžne napätie $$\sigma_1$$ má po celej trajektórii $$MN$$ rovnakú veľkosť. Potom je možné písať túto rovnicu:

$$
X=\sigma_1 \cdot \sum{dU} \cdot \cos{\beta_A}
\tag{10.12}
$$

Výraz $$\sum{dU} \cdot \cos\beta_A$$ je priemet plochy vrchlíku do smeru kolmého k smeru ťahania. Je to plocha kruhu o priemere $$D_{MN}$$ rovného úsečke $$MN$$:

$$
X=\sigma_1 \cdot \frac{\pi \cdot D^2_{MN}}{4}
\tag{10.13}
$$



Pre veľkosť ťahovej sily je rozhodujúca vodorovná sila vo výstupnom priereze z pásma deformácie. Toto pásmo je podľa obr. 271 ohraničené dvomi guľovými vrchlíkmi, ktorých obrys tvoria trajektórie $$A-A$$ a $$B-B$$. Uvažujme zložitejší prípad ťahania s protiťahom $$P_d$$. Tento protiťah vyvolá na trajektórii $$A-A$$ pozdĺžne ťahové napätia $$\sigma_d$$. Vlastná ťahová sila sa vo výstupnom priečnom priereze $$B-B$$ rovná súčinu plochy tyče po ťahaní $$U_1$$ a stredného pozdĺžneho napätia $$\sigma_1$$: $$P=U_1 \cdot \sigma_1$$. Táto sila sa potom ešte zväčší o odpor trenia vo valcovitej kalibračnej časti prievlaku.

<figure><img src="../../.gitbook/assets/napatia_v_elemente_objemu.png" alt=""><figcaption></figcaption></figure>
<p align="center">Obr. 271. Napätie na element objemu materiálu v pásme deformácie</p>

Pre riešenie úlohy vytkneme v pásme deformácie elementárny objem o hrúbke $$dl=\frac{dx}{\cos{\alpha}}$$. Tento elementárny objem je obmedzený dvoma nekonečne blízkymi guľovými plochami, ktorých obrysy zvierajú s kužeľovým obrysom prievlaku uhol $$(90^\circ-\beta)$$, uhol $$\beta$$ je uhol vonkajšieho trenia. Predĺžená trajektória pozdĺžnych napätí vychádzajúce z priesečníkov oboch obrysov elementárneho objemu pásma deformácie s kužeľovým obrysom prievlaku pretínajú os ťahania v bodoch $$O_1$$ a $$O_2$$. Na elementárnej ploche o dĺžke $$dl$$ pôsobia normálové napätia $$\sigma_n$$ a dotyčnicové napätia $$\tau=\mu \cdot \sigma_n$$. Výsledný vektor zložiek $$\sigma_n$$ a $$\tau$$ tvoria vektor napätí $$\sigma_\tau$$ ktorého smer sa s prijateľnou približnosťou zhoduje so smerom dotyčníc k trajektóriám $$M_1N_1$$ a $$M_2N_2$$ z okrajových bodov šírky $$dl$$.

Pokiaľ vytkneme tento elementárny objem pásma deformácie, musíme účinok susediacich vrstiev materiálu nahradiť napätiami $$\sigma_1$$ a $$(\sigma_1+d\sigma_1)$$. Označme tetivu $$M_2N_2$$ ako priemer $$D_x$$. Je to priemer priečneho prierezu $$U_x=\frac{\pi \cdot D^2_x}{4}$$. S prihliadnutím k rovnici (10.8) až (10.13) môžeme písať takúto diferenciálnu rovnicu rovnováhy napätí pôsobiacich vo vodorovnom smere na elementárny objem pásma deformácie:

$$
U_x \cdot \sigma_1+d(U_x \cdot \sigma_1)-U_x \cdot \sigma_1+\pi \cdot D_x \cdot \frac{dx}{\cos{\alpha}} \cdot \sigma_n \cdot (\sin{\alpha}+\mu \cdot \cos{\alpha})=0
\tag{10.14}
$$

pričom:

$$
\begin{aligned}
x=\frac{D_x-d_1}{2\tan{\alpha}};\quad dx=\frac{dD_x}{2\tan{\alpha}}\\
d(U_x \cdot \sigma_1)=d\left(\frac{\pi \cdot D^2_x}{4} \cdot \sigma_1\right)=\frac{\pi}{4}(D^2_x \cdot d\sigma_1+2\sigma_1 \cdot D_x \cdot dD_x)
\end{aligned}
$$

Pokiaľ túto rovnicu vydelíme výrazom $$\frac{\pi \cdot D^2_x}{4}$$, dostávame po úprave vzťah:

$$
d\sigma_1+2\sigma_1 \cdot \frac{dD_x}{D_x}+\frac{2 \cdot dD_x}{D_x} \cdot \sigma_n \cdot (1+\mu \cdot \cot\alpha)=0
\tag{10.15}
$$

Podmienku plasticity podľa rovnice (10.2) je možné tiež písať v tvare:

$$
\sigma_n=(\sigma_K-\sigma_1) \cdot \cos^2\beta
$$

Z tejto rovnice a z rovnice (10.15) vychádza pre pozdĺžne napätie diferenciálna rovnica:

$$
\frac{d\sigma_1}{(\sigma_1-\sigma_K) \cdot \cos^2{\beta} \cdot (1+\mu \cdot \cot\alpha)-\sigma_1}=\frac{2 \cdot dD_x}{D_x}
\tag{10.16}
$$

Pre zjednodušenie označme konštantný výraz $$[\cos^2{\beta} \cdot (1+\mu \cdot \cot\alpha)-1]$$ ako veličinu $$a$$.
Potom je možné rovnicu (10.16) prepísať do tvaru:

$$
\frac{d\sigma_1}{\sigma_1-\sigma_K \cdot \frac{a+1}{a}}=2a \cdot \frac{dD_x}{D_x}
\tag{10.17}
$$

Integrovaním dostávame rovnicu:

$$
\ln\left(\sigma_1-\sigma_K \cdot \frac{a+1}{a}\right)=2a \cdot \ln{D_x}+\ln{C}
\tag{10.18}
$$

Integračná konštanta $$C$$ je stanovená z medznej podmienky, že pri $$D_x=d_0$$, to jest v reze $$A-A$$, je $$\sigma_1=\sigma_d$$:

$$
\begin{aligned}
\ln\left(\sigma_d-\sigma_K \cdot \frac{a+1}{a}\right)=2a \cdot \ln{d_0}+\ln{C}\\
C=\frac{\sigma_d-\sigma_K \cdot \frac{a+1}{a}}{d_0^{2a}}
\end{aligned}
\tag{10.19}
$$

Po dosadení do výrazu (10.18) vychádza rovnica tohoto tvaru:

$$
\ln\left(\sigma_1-\sigma_K \cdot \frac{a+1}{a}\right)=2a \cdot \ln{D_x}+\ln{\frac{\sigma_d-\sigma_K \cdot \frac{a+1}{a}}{d_0^{2a}}}
$$

Vo výstupnom priereze $$B-B$$ je podľa tejto rovnice možné písať výraz pre pozdĺžne napätie $$\sigma_{1B}$$:

$$
\sigma_{1B}-\sigma_K \cdot \frac{a+1}{a}=\left(\sigma_d-\sigma_K \cdot \frac{a+1}{a}\right) \cdot \left(\frac{d_1}{d_0} \right)^{2a}
\tag{10.20}
$$

Z tohto výrazu vychádza konečný tvar rovnice pre pozdĺžne napätia vo výstupnom priereze $$B-B$$ pásma deformácie:

$$
\sigma_{1B}=\sigma_K \cdot \frac{a+1}{a}\left[1-\left(\frac{d_1}{d_0}\right)^{2a}\right]+\sigma_d \cdot \left(\frac{d_1}{d_0}\right)^{2a}
\tag{10.21}
$$

Výsledná ťahová sila v tomto priereze pásma deformácie sa musí počítať ako súčet elementárnych síl $$dP$$, pôsobiacich na elementárnej ploche $$dU_1$$ výstupného prierezu, pretože vodorovné zložky napätia $$\sigma_{1B}$$ nie sú v tomto priereze rozdelené rovnomerne. Napätia $$\sigma_{1B}$$ sú kolmé na trajektóriu $$B-B$$. Podľa obr. 272 sú skutočné pozdĺžne napätia rozdelené v priečnom priereze podľa nejakej krivky.

<figure><img src="../../.gitbook/assets/napatie_vo_vystupnom_priereze.png" alt=""><figcaption></figcaption></figure>
<p align="center">Obr. 272. Napätie vo výstupnom priereze pásma deformácie</p>

V ľubovoľnom bode trajektórie $$B-B$$ zviera  napätie $$\sigma_{1B}$$ s vodorovnou osou ťahania uhol $$\delta$$, ktorý sa mení od hodnoty $$\delta=0$$ do $$\delta=(\alpha+\beta)$$. Výsledná ťahová sila

$$
P=\sum{dP}=\sum\sigma_{1B} \cdot dU_{B}=\sigma_{1B} \cdot U_B
$$

pričom $$U_B$$ je plocha guľového vrchlíku $$B-B$$. Podľa obrázku 272 platí medzi plochou vrchlíku a priečnou plochou kruhového prierezu $$B-B$$ tento vzťah:

$$
\frac{U_B}{U_1}=\frac{\pi(r_1^2+h^2)}{\pi \cdot r_1^2}=1+\tan^2\frac{\alpha+\beta}{2}=\frac{1}{\cos^2{\frac{\alpha+\beta}{2}}}
$$

Za použitia týchto vzťahov je možné vypočítať priemernú hodnotu pozdĺžneho napätia vo výstupnom priereze $$B-B$$:

$$
\begin{aligned}
\sigma_1=\frac{1}{\cos^2{\frac{\alpha+\beta}{2}}} \cdot \sigma_{1B}\\
\sigma_1=\frac{1}{\cos^2{\frac{\alpha+\beta}{2}}} \cdot \left(\sigma_K \cdot \frac{a+1}{a}\left[1-\left(\frac{d_1}{d_0}\right)^{2a}\right]+\sigma_d \cdot \left(\frac{d_1}{d_0}\right)^{2a}\right)
\end{aligned}
\tag{10.22}
$$

Výsledná ťahová sila potrebná na deformáciu v kužeľovej časti prievlaku je potom rovná 

$$
P=\frac{\pi \cdot d_1^2}{4} \cdot \sigma_1
$$

Celková ťahová sila sa ešte zväčší o odpor trenia vo valcovej časti prievlaku.


