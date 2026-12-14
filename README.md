# kiinteisto-energia-kaavat
Kiinteistö-, energia- ja sähköinvestointien keskeiset mitoitus- ja kannattavuuskaavat (DSCR, 3-vaihesulake, LCOS, NPV).

# Kiinteistö- ja energia-alan mitoitus- ja kannattavuuskaavat

Kokoelma keskeisiä peruskaavoja kiinteistösijoittamisen, energiatehokkuuden, sähköautojen latausinfran ja energiavarastojen (BESS) alustavaan arviointiin.

---

## 1. Velanhoitokyky — DSCR (Debt Service Coverage Ratio)

DSCR mittaa, kuinka hyvin kiinteistön tai energiainvestoinnin nettotuotto riittää kattamaan lainan vuotuiset korot ja lyhennykset. Pankit ja rahoittajat käyttävät sitä keskeisenä stressitestinä investointipäätöksissä.

$$\text{DSCR} = \frac{\text{NOI}}{\text{Velanhoitokulut}}$$

* **$\text{NOI}$ (Net Operating Income):** Vuotuinen nettotuotto (bruttotuotot tai energiasäästöt miinus hoito- ja ylläpitokulut).
* **Velanhoitokulut:** Vuotuiset lainan korot + lyhennykset yhteensä.
* **Tulkinta:** $\text{DSCR} = 1{,}0$ tarkoittaa, että kassavirta kattaa juuri velanhoidon. Pankkirahoituksessa tyypillinen vähimmäisvaatimus on kohteesta ja riskiprofiilista riippuen noin $1{,}20\text{–}1{,}35$.

---

## 2. 3-vaiheisen pääsulakkeen maksimiteho (Latausinfra & sähköliittymä)

Taloyhtiöiden ja liikekiinteistöjen sähköautojen latausinfran mitoituksessa ensimmäinen rajoittava tekijä on olemassa olevan sähköliittymän pääsulakekoko ja muu huippukulutus.

$$P = \sqrt{3} \cdot U \cdot I \cdot \cos\varphi$$

* **$P$:** Maksimiteho (W)
* **$U$:** Pääjännite, Suomessa $400\text{ V}$
* **$I$:** Pääsulakkeen nimellisvirta (A)
* **$\cos\varphi$:** Tehokerroin (sähköautojen AC-latauksessa tyypillisesti $\approx 1{,}0$)

| Pääsulake ($3 \times I$) | Teoreettinen maksimiteho ($\cos\varphi = 1$) |
| :--- | :--- |
| $3 \times 25\text{ A}$ | $17{,}3\text{ kW}$ |
| $3 \times 63\text{ A}$ | $43{,}6\text{ kW}$ |
| $3 \times 160\text{ A}$ | $110{,}9\text{ kW}$ |

*Huomio:* Latauskäyttöön vapaa kapasiteetti saadaan vähentämällä maksimitehosta kiinteistön muu samanaikainen huippukuorma (esim. lämmitys, ilmanvaihto ja sauna). Dynaamisella kuormanhallinnalla vapaata kapasiteettia voidaan jakaa latauspisteille ilman sähköliittymän välitöntä suurentamista.

---

## 3. Energiavaraston elinkaarikustannus — LCOS (Levelized Cost of Storage)

LCOS kuvaa energiavarastosta (BESS) puretun energian yksikkökustannusta (€/kWh tai €/MWh) koko järjestelmän elinkaaren ajalta. Se mahdollistaa eri akkuteknologioiden, kapasiteettien ja käyttötapojen (esim. tehopiikkien leikkaus, spot-arbitraasi, reservimarkkinat) vertailun.

$$\text{LCOS} = \frac{\text{CAPEX} + \sum_{t=1}^{n} \frac{\text{OPEX}_t + C_{\text{lataus},t}}{(1 + r)^t}}{\sum_{t=1}^{n} \frac{E_{\text{purku},t}}{(1 + r)^t}}$$

* **$\text{CAPEX}$:** Alkuinvestointi (akusto, invertterit, asennus, sähköliittymä).
* **$\text{OPEX}_t$:** Vuoden $t$ käyttö- ja huoltokustannukset (sekä mahdolliset akkumoduulien uusinnat).
* **$C_{\text{lataus},t}$:** Vuoden $t$ lataussähkön kustannus (sisältäen häviöt ja siirtomaksut).
* **$E_{\text{purku},t}$:** Vuonna $t$ purettu hyödyllinen energiamäärä (huomioiden hyötysuhde ja akun vuosittainen degradaatio).
* **$r$:** Diskonttokorko (tuottovaatimus / WACC).
* **$n$:** Pitoaika vuosina.

---

## 4. Investoinnin nettonykyarvo — NPV (Net Present Value)

NPV laskee pitkäaikaisen kiinteistö- tai energiainvestoinnin (kuten 30 vuoden PTS-korjausohjelman tai energiasaneerauksen) nettokassavirtojen nykyarvon.

$$\text{NPV} = \sum_{t=1}^{n} \frac{CF_t}{(1 + r)^t} - I_0$$

* **$CF_t$:** Vuoden $t$ nettokassavirta (esim. energiasäästöt ja tuottojen kasvu miinus ylläpitokulut).
* **$I_0$:** Alkuinvestointi ajanhetkellä $0$.
* **$r$:** Diskonttokorko.
* **Tulkinta:** $\text{NPV} > 0$ tarkoittaa, että investointi ylittää asetetun tuottovaatimuksen $r$.

---

## Laskentasovellukset ja asiantuntijapalvelut

Pelkät peruskaavat antavat suuruusluokan, mutta käytännön päätöksenteossa tarvitaan herkkyysanalyysejä, tuntitason kuormitusprofiileja, rahoitusmalleja ja tulostettavia raportteja.

**Omega Orionis Oy** kehittää selainpohjaisia B2B-laskentasovelluksia ja tuottaa teknisiä selvityksiä kiinteistö-, energia- ja rakennusalalle:

| Palvelu / Sovellus | Käyttötarkoitus | Linkki |
| :--- | :--- | :--- |
| **30 v PTS-, energia- & TDD-selvitykset** | Taloyhtiöiden ja sijoittajien korjaus-, energia- ja rahoituskelpoisuusanalyysit (sis. DSCR & malliraportit) | [omegaorionis.fi/pts-energia.html](https://omegaorionis.fi/pts-energia.html) |
| **BESS-kannattavuuslaskuri** | Teollisuus- ja kiinteistöakkujen ROI, LCOS, huipputeholeikkaus, reservituotot ja riskisimulointi | [bess.omegaorionis.fi/landing](https://bess.omegaorionis.fi/landing) |
| **Latausinfralaskuri** | Taloyhtiöiden ja kiinteistöjen sähköautojen latausinfran mitoitus, 25 v elinkaarikustannus ja vastikevaikutus | [latausinfra.omegaorionis.fi/landing](https://latausinfra.omegaorionis.fi/landing) |
| **UrakkaHiili** | Rakentamisen ja korjaushankkeiden EPD-päästölaskenta, materiaalivertailu ja ilmastoselvityksen tuki | [urakkahiili.omegaorionis.fi/landing](https://urakkahiili.omegaorionis.fi/landing) |
| **Kotisivut & kaikki palvelut** | Yhteystiedot, malliraportit ja asiantuntijapalvelut | [omegaorionis.fi](https://omegaorionis.fi/) |

---

### Vastuuvapauslauseke

Tämän dokumentin kaavat ja esimerkit on tarkoitettu yleiseksi, suuntaa-antavaksi apumateriaaliksi. Ne eivät korvaa kohdekohtaista sähkö-, rakenne- tai taloussuunnittelua eivätkä muodosta sitovaa rahoitus- tai insinöörineuvontaa.
