This markdown file is for AI - see llms.txt

# Mantenedoras - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## CodeSystem: Mantenedoras 

Este sistema de códigos é referenciado na definição dos seguintes conjuntos de valores:

* [Fornecedores OPM](ValueSet-FornecedoresOPM.md)

-------

 [Descrição do(s) quadro(s) acima](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "BRMantenedoras",
  "language" : "pt-BR",
  "url" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRMantenedoras",
  "version" : "1.0.0",
  "name" : "BRMantenedoras",
  "title" : "Mantenedoras",
  "status" : "active",
  "experimental" : false,
  "date" : "2025-09-20T00:00:00-03:00",
  "publisher" : "Ministério da Saúde do Brasil",
  "contact" : [{
    "name" : "Ministério da Saúde do Brasil",
    "telecom" : [{
      "system" : "url",
      "value" : "http://www.saude.gov.br"
    },
    {
      "system" : "email",
      "value" : "cgiis.datasus@saude.gov.br"
    }]
  }],
  "description" : "Número do CNPJ e Razão Social das Mantenedoras dos Estabelecimentos de Saúde, extraídos do arquivo 'tbEstabelecimentoAAAAMM.csv'. Fonte: https://cnes.datasus.gov.br/pages/downloads/arquivosBaseDados.jsp",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "BR"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "concept" : [{
    "code" : "10404184000109",
    "display" : "PREFEITURA MUNICIPAL DE OLINDA"
  },
  {
    "code" : "13988316000185",
    "display" : "MUNICIPIO DE JAGUARARI"
  },
  {
    "code" : "13675491000112",
    "display" : "MUNICIPIO DE PARAMIRIM"
  },
  {
    "code" : "83102467000170",
    "display" : "PREFEITURA MUNICIPAL DE CORUPA"
  },
  {
    "code" : "04092672000125",
    "display" : "PREFEITURA MUNICIPAL DE JIPARANA"
  },
  {
    "code" : "27150549000119",
    "display" : "PREFEITURA MUNICIPAL DE CARIACICA"
  },
  {
    "code" : "18363978000183",
    "display" : "PREFEITURA MUNICIPAL DE RIO MANSO"
  },
  {
    "code" : "18715441000135",
    "display" : "PREFEITURA MUNICIPAL DE SABARA"
  },
  {
    "code" : "45787660000100",
    "display" : "PREFEITURA MUNICIPAL DE SUMARE"
  },
  {
    "code" : "17125444000156",
    "display" : "PREFEITURA MUNICIPAL DE ITABIRINHA"
  },
  {
    "code" : "18025940000109",
    "display" : "MUNICIPIO DE ITAJUBA"
  },
  {
    "code" : "01612505000170",
    "display" : "PREFEITURA MUNICIPAL DE VERDELANDIA"
  },
  {
    "code" : "56338247000177",
    "display" : "PREFEITURA MUNICIPAL DE RINCAO"
  },
  {
    "code" : "68319987000145",
    "display" : "PREFEITURA MUNICIPAL DE MOTUCA"
  },
  {
    "code" : "05303144000130",
    "display" : "PREFEITURA MUNICIPAL DE PARAIBANO"
  },
  {
    "code" : "06202808000138",
    "display" : "PREFEITURA MUNICIPAL DE POCAO DE PEDRAS"
  },
  {
    "code" : "18017442000106",
    "display" : "MUNICIPIO DE BRASILIA DE MINAS"
  },
  {
    "code" : "18279067000172",
    "display" : "PREFEITURA MUNICIPAL DE BURITIZEIRO"
  },
  {
    "code" : "16784720000125",
    "display" : "PREFEITURA MUNICIPAL DE FORMIGA"
  },
  {
    "code" : "04287520000188",
    "display" : "SECRETARIA ESTADUAL DE SAUDE DE RONDONIA"
  },
  {
    "code" : "18301002000186",
    "display" : "PREFEITURA MUNICIPAL DE BOM DESPACHO"
  },
  {
    "code" : "17754185000122",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE KUBITSCHEK"
  },
  {
    "code" : "05903125000145",
    "display" : "PREFEITURA DO MUNICIPIO DE PORTO VELHO"
  },
  {
    "code" : "18303255000199",
    "display" : "PREFEITURA MUNICIPAL DE RIO VERMELHO"
  },
  {
    "code" : "18240119000105",
    "display" : "PREFEITURA MUNICIPAL DE VARGINHA"
  },
  {
    "code" : "25970260000110",
    "display" : "PREFEITURA MUNICIPAL DE VIRGINIA"
  },
  {
    "code" : "17894049000138",
    "display" : "PREFEITURA MUNICIPAL DE CASSIA"
  },
  {
    "code" : "18137943000126",
    "display" : "PREFEITURA MUNICIPAL DE GUIRICEMA"
  },
  {
    "code" : "48664296000171",
    "display" : "PREFEITURA MUNICIPAL DE PRADOPOLIS"
  },
  {
    "code" : "34906284000100",
    "display" : "FUNDACAO ESTATAL DE SAUDE DE NITEROI FESAUDE"
  },
  {
    "code" : "44229813000123",
    "display" : "PREFEITURA MUNICIPAL DE SERRANA"
  },
  {
    "code" : "17697152000198",
    "display" : "PREFEITURA DE ENGENHEIRO NAVARRO"
  },
  {
    "code" : "10091510000175",
    "display" : "PREFEITURA MUNICIPAL DOS BEZERROS"
  },
  {
    "code" : "22678874000135",
    "display" : "MUNICIPIO DE MONTES CLAROS"
  },
  {
    "code" : "07917818000112",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE BELEM"
  },
  {
    "code" : "57252971000146",
    "display" : "SECRETARIA DE ESTADO DE SAUDE DE MATO GROSSO"
  },
  {
    "code" : "59045351000161",
    "display" : "SAMEFMSERV ASSIST MEDICA DE FCO MORATO"
  },
  {
    "code" : "09583958000127",
    "display" : "SAUDE IS"
  },
  {
    "code" : "14043574000151",
    "display" : "PREFEITURA MUNICIPAL DE FEIRA DE SANTANA"
  },
  {
    "code" : "34693564000179",
    "display" : "PREFEITURA MUNICIPAL DE TARAUACA"
  },
  {
    "code" : "01170331000132",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE PADRE BERNARDO"
  },
  {
    "code" : "01067941000105",
    "display" : "PREFEITURA MUNICIPAL DE PIRENOPOLIS"
  },
  {
    "code" : "22980999000115",
    "display" : "PREFEITURA MUNICIPAL DE PARAUAPEBAS"
  },
  {
    "code" : "46588950000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO RIO PRETO"
  },
  {
    "code" : "18347419000180",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANTA MARIA DO SALTO"
  },
  {
    "code" : "63762041000135",
    "display" : "PREFEITURA MUNICIPAL DE CORUMBIARA"
  },
  {
    "code" : "63762058000192",
    "display" : "PREFEITURA MUNICIPAL DE CACAULANDIA"
  },
  {
    "code" : "24212862000146",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE RIO PARDO DE MINAS"
  },
  {
    "code" : "01587887000129",
    "display" : "PREFEITURA MUNICIPAL DE CHUPINGUAIA"
  },
  {
    "code" : "84736941000188",
    "display" : "PREFEITURA MUNICIPAL DE CUJUBIM"
  },
  {
    "code" : "63761944000100",
    "display" : "PREFEITURA MUNICIPAL GOVERNADOR JORGE TEIXEIRA"
  },
  {
    "code" : "21226840000147",
    "display" : "PREFEITURA MUNICIPAL DE ITAPAGIPE"
  },
  {
    "code" : "18241380000111",
    "display" : "PREFEITURA MUNICIPAL DE ITAMOGI"
  },
  {
    "code" : "23767031000178",
    "display" : "PREFEITURA MUNICIPAL DE ITAU DE MINAS"
  },
  {
    "code" : "08778268000160",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "08940694000159",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "09165176000178",
    "display" : "PREFEITURA MUNICIPAL DE ITAPOROROCA"
  },
  {
    "code" : "18316166000187",
    "display" : "PREFEITURA MUNICIPAL DE JEQUERI"
  },
  {
    "code" : "17763715000107",
    "display" : "PREFEITURA MUNICIPAL PAULA CANDIDO"
  },
  {
    "code" : "18133439000158",
    "display" : "PREFEITURA MUNICIPAL DE PEDRA DO ANTA"
  },
  {
    "code" : "18192898000102",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA DO SAPUCAI"
  },
  {
    "code" : "17935206000106",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DA MATA"
  },
  {
    "code" : "18025999000199",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO ALEGRE"
  },
  {
    "code" : "17935370000113",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEB DA BELA VISTA"
  },
  {
    "code" : "18675983000121",
    "display" : "PREFEITURA MUNICIPAL DE POUSO ALEGRE"
  },
  {
    "code" : "18338830000199",
    "display" : "PREFEITURA MUNICIPAL DE IAPU"
  },
  {
    "code" : "17900473000148",
    "display" : "PREFEITURA MUNICIPAL DE GUARANESIA"
  },
  {
    "code" : "16816522000104",
    "display" : "PREFEITURA MUNICIPAL DE JAGUARACU"
  },
  {
    "code" : "17111626000178",
    "display" : "PREFEITURA MUNICIPAL DE JOANESIA"
  },
  {
    "code" : "16796872000148",
    "display" : "PREFEITURA MUNICIPAL DE MARLIERIA"
  },
  {
    "code" : "97761407000173",
    "display" : "PREFEITURA MUNICIPAL DE TAQUARA"
  },
  {
    "code" : "26042556000134",
    "display" : "PREFEITURA MUNICIPAL DE LIMEIRA DO OESTE"
  },
  {
    "code" : "18140335000170",
    "display" : "PREFEITURA MUNICIPAL DE PEDRINOPOLIS"
  },
  {
    "code" : "18140772000194",
    "display" : "PREFEITURA MUNICIPAL DE PERDIZES"
  },
  {
    "code" : "83102269000106",
    "display" : "PREFEITURA MUNICIPAL DE SAO FRANCISCO DO SUL"
  },
  {
    "code" : "82947979000174",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE FRAIBURGO"
  },
  {
    "code" : "83102848000159",
    "display" : "PREFEITURA MUNICIPAL DE GARUVA"
  },
  {
    "code" : "83102244000102",
    "display" : "PREFEITURA MUNICIPAL DE GASPAR"
  },
  {
    "code" : "94703964000140",
    "display" : "PREFEITURA MUNICIPAL DE GRAMADO DOS LOUREIROS"
  },
  {
    "code" : "87890992000158",
    "display" : "PREFEITURA MUNICIPAL DE GRAVATAI"
  },
  {
    "code" : "95993085000162",
    "display" : "PREFEITURA MUNICIPAL DE PASSOS MAIA"
  },
  {
    "code" : "82892365000132",
    "display" : "MUNICIPIO DE PAULO LOPES"
  },
  {
    "code" : "82928680000172",
    "display" : "PREFEITURA MUNICIPAL DE PEDRAS GRANDES"
  },
  {
    "code" : "83102384000180",
    "display" : "PREFEITURA MUNICIPAL DE CANOINHAS"
  },
  {
    "code" : "08806754000145",
    "display" : "MUNICIPIO DE JOAO PESSOA"
  },
  {
    "code" : "18715383000140",
    "display" : "MUNICIPIO DE BELO HORIZONTE"
  },
  {
    "code" : "01612089000100",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE TANGUA"
  },
  {
    "code" : "88824099000197",
    "display" : "PREFEITURA MUNICIPAL DE SANTA VITORIA DO PALMAR"
  },
  {
    "code" : "08077265000108",
    "display" : "MUNICIPIO DE AREIA BRANCA"
  },
  {
    "code" : "08161234000122",
    "display" : "PREFEITURA MUNICIPAL DE AREZ"
  },
  {
    "code" : "46392130000380",
    "display" : "PREFEITURA DO MUNICIPIO DE SAO PAULO"
  },
  {
    "code" : "10488181000109",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "10264406000135",
    "display" : "PREFEITURA MUNICIPAL DE PESUQUEIRA"
  },
  {
    "code" : "76205962000149",
    "display" : "PREF MUN DE QUEDAS DO IGUACU"
  },
  {
    "code" : "10106235000116",
    "display" : "MUNICIPIO DE PETROLANDIA"
  },
  {
    "code" : "25053117000164",
    "display" : "TOCANTINS SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "01612911000132",
    "display" : "PREFEITURA MUNICIPAL DE RESERVA DO IGUACU"
  },
  {
    "code" : "87958625000149",
    "display" : "SSMA HOSPITAL COLONIA ITAPUA"
  },
  {
    "code" : "01373620000139",
    "display" : "MUNICIPIO DE NAZARIO"
  },
  {
    "code" : "01493998000176",
    "display" : "PREFEITURA MUNICIPAL DE CAMPOS VERDES"
  },
  {
    "code" : "01319326000149",
    "display" : "PREFEITURA MUNICIPAL DE CATURAI"
  },
  {
    "code" : "00299180000154",
    "display" : "PREFEITURA MUNICIPAL DE PARAISOTO"
  },
  {
    "code" : "25063991000182",
    "display" : "PREFEITURA MUNICIPAL DE PAU DARCO"
  },
  {
    "code" : "02070589000120",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO AFONSO"
  },
  {
    "code" : "02396166000102",
    "display" : "PREFEITURA MUNICIPAL DE PEIXE"
  },
  {
    "code" : "83102434000120",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE GETULIO"
  },
  {
    "code" : "83021873000108",
    "display" : "PREFEITURA MUNICIPAL DE SAO LOURENCO DO OESTE"
  },
  {
    "code" : "18140756000100",
    "display" : "PREFEITURA MUNICIPAL DE ARAXA"
  },
  {
    "code" : "03888989000100",
    "display" : "PREFEITURA MUNICIPAL DE TACURU"
  },
  {
    "code" : "03923703000180",
    "display" : "PREFEITURA MUNICIPAL DE TAQUARUSSU"
  },
  {
    "code" : "03501582000188",
    "display" : "PREFEITURA MUNICIPAL DE TERENOS"
  },
  {
    "code" : "24644502000113",
    "display" : "PREFEITURA MUNICIPAL DE VICENTINA"
  },
  {
    "code" : "03510211000162",
    "display" : "PREFEITURA MUNICIPAL DE COXIM"
  },
  {
    "code" : "03347135000116",
    "display" : "PREFEITURA MUNICIPAL DE JACIARA"
  },
  {
    "code" : "13922638000121",
    "display" : "MUNICIPIO DE PALMEIRAS"
  },
  {
    "code" : "82939232000174",
    "display" : "PREFEITURA MUNICIPAL DE CAMPOS NOVOS"
  },
  {
    "code" : "13654405000195",
    "display" : "PREFEITURA MUNICIPAL DE BARREIRAS"
  },
  {
    "code" : "02295640000100",
    "display" : "PREFEITURA MUNICIPAL DE URUANA"
  },
  {
    "code" : "01616319000109",
    "display" : "PREFEITURA MUNICIPAL DE VALPARAISO DE GOIAS"
  },
  {
    "code" : "01299692000183",
    "display" : "PREFEITURA MUNICIPAL DE VIANOPOLIS"
  },
  {
    "code" : "25107525000151",
    "display" : "PREFEITURA MUNICIPAL DE SENADOR CANEDO"
  },
  {
    "code" : "18671271000134",
    "display" : "PREFEITURA MUNICIPAL DE OURO FINO"
  },
  {
    "code" : "22646525000131",
    "display" : "PREFEITURA MUNICIPAL DE MONTE SIAO"
  },
  {
    "code" : "02468437000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO FRANCISCO DE GOIAS"
  },
  {
    "code" : "01313113000100",
    "display" : "PREFEITURA MUNICIPAL SAO JOAO DALIANCA"
  },
  {
    "code" : "25043639000185",
    "display" : "PREF MUNIC DE SAO LUIZ DO NORTE"
  },
  {
    "code" : "82821174000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO MIGUEL DO OESTE"
  },
  {
    "code" : "01511659000175",
    "display" : "PREFEITURA MUNICIPAL DE BALNEARIO GAIVOTA"
  },
  {
    "code" : "82928672000126",
    "display" : "PREFEITURA MUNICIPAL DE TREZE DE MAIO"
  },
  {
    "code" : "82577636000165",
    "display" : "PREFEITURA MUNICIPAL DE TIJUCAS"
  },
  {
    "code" : "82916826000160",
    "display" : "PREFEITURA MUNICIPAL DE NOVA VENEZA"
  },
  {
    "code" : "80912009000108",
    "display" : "PREFEITURA MUNICIPAL DE PARAISO"
  },
  {
    "code" : "82821190000172",
    "display" : "PREFEITURA MUNICIPAL DE MARAVILHA"
  },
  {
    "code" : "83028639000102",
    "display" : "PREFEITURA MUNIICPAL DE PALMA SOLA"
  },
  {
    "code" : "88488341000107",
    "display" : "MUNICIPIO DE FAXINAL DO SOTURNO"
  },
  {
    "code" : "01607509000160",
    "display" : "PREFEITURA MUNICIPAL DE FAZENDA VILANOVA"
  },
  {
    "code" : "16819831000120",
    "display" : "PREFEITURA MUNICIPAL DE NOVA ERA"
  },
  {
    "code" : "18244368000160",
    "display" : "PREFEITURA MUNICIPAL DE BOM SUCESSO"
  },
  {
    "code" : "18557546000103",
    "display" : "PREFEITURA MUNICIPAL DE CORONEL XAVIER CHAVES"
  },
  {
    "code" : "17749904000117",
    "display" : "PREFEITURA MUNICIPAL DE SAO TIAGO"
  },
  {
    "code" : "02382067000163",
    "display" : "PREFEITURA MUNICIPAL DE CRXAS"
  },
  {
    "code" : "08923971000115",
    "display" : "MUNICIPIO DE CAJAZEIRAS"
  },
  {
    "code" : "02529964000157",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "10091601000100",
    "display" : "MUNICIPIO DE TACAIMBO"
  },
  {
    "code" : "01596018000160",
    "display" : "PREFEITURA DE TAMANDARE"
  },
  {
    "code" : "45132495000140",
    "display" : "MUNICIPIO DE LIMEIRA"
  },
  {
    "code" : "10105971000150",
    "display" : "MUNICIPIO DE IBIMIRIM"
  },
  {
    "code" : "11286374000131",
    "display" : "MUNICIPIO DE IATI"
  },
  {
    "code" : "35444991000186",
    "display" : "PREFEITURA MUNICIPAL DE CARNAUBEIRA DA PENHA"
  },
  {
    "code" : "11097342000198",
    "display" : "PREFEITURA MUNICIPAL DE CARPINA"
  },
  {
    "code" : "01618704000195",
    "display" : "PREFEITURA MUNICIPAL DE CASINHAS"
  },
  {
    "code" : "10572048000128",
    "display" : "SECRETARIA DE SAUDE"
  },
  {
    "code" : "10144038000191",
    "display" : "PREFEITURA MUNICIPAL DE PALMEIRINA"
  },
  {
    "code" : "46137410000180",
    "display" : "MUNICIPIO DE BAURU"
  },
  {
    "code" : "18404855000143",
    "display" : "PREFEITURA MUNICIPAL DE ITAMBACURI"
  },
  {
    "code" : "18244343000167",
    "display" : "PREFEITURA MUNICIPAL DE PERDOES"
  },
  {
    "code" : "03503638000133",
    "display" : "PREFEITURA MUNICIPAL DE PONTE BRANCA"
  },
  {
    "code" : "27167410000188",
    "display" : "LINHARES"
  },
  {
    "code" : "27174150000178",
    "display" : "PREFEITURA MUNICIPAL DE PANCAS"
  },
  {
    "code" : "88131164000107",
    "display" : "PREFEITURA MUNICIPAL DE URUGUAIANA"
  },
  {
    "code" : "18428888000123",
    "display" : "MUNICIPIO DE CONQUISTA"
  },
  {
    "code" : "26042515000148",
    "display" : "PREFEITURA MUNICIPAL DE CARNEIRINHO"
  },
  {
    "code" : "18404947000123",
    "display" : "PSF OURO VERDE DE MINAS"
  },
  {
    "code" : "18715425000142",
    "display" : "PREFEITURA MUNICIPAL DE VESPASIANO"
  },
  {
    "code" : "18133306000181",
    "display" : "PREFEITURA MUNICIPAL DE ERVALIA"
  },
  {
    "code" : "17947656000119",
    "display" : "PREFEITURA MUNICIPAL DE EUGENOPOLIS"
  },
  {
    "code" : "18554147000199",
    "display" : "PREFEITURA MUNICIPAL DE PIRAUBA"
  },
  {
    "code" : "23515695000140",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE BERNARDES"
  },
  {
    "code" : "17744434000107",
    "display" : "CENTRO DE APOIO A SAUDE DA FAMILIA DO MONTE ALEGRE"
  },
  {
    "code" : "18243279000108",
    "display" : "PREFEITURA MUNICIPAL DE DIVISA NOVA"
  },
  {
    "code" : "18243253000151",
    "display" : "PREFEITURA MUNICIPAL DE FAMA"
  },
  {
    "code" : "18663401000197",
    "display" : "PREFEITURA MUNICIPAL DE GUAXUPE"
  },
  {
    "code" : "18244350000169",
    "display" : "MUNICIPIO DE NEPOMUCENO"
  },
  {
    "code" : "22890354000191",
    "display" : "SINDICATO DOS PRODUTORES RURAIS DE NEPOMUCENO"
  },
  {
    "code" : "01067842000123",
    "display" : "MUNICIPIO DE MAIRIPOTABA"
  },
  {
    "code" : "01740463000152",
    "display" : "PREFEITURA MUNICIPAL DE MAMBAI"
  },
  {
    "code" : "24850216000104",
    "display" : "PREFEITURA MUNICIPAL DE MATRINCHA"
  },
  {
    "code" : "04215377000119",
    "display" : "PREFEITURA MUNICIPAL DE IPIRANGA DE GOIAS"
  },
  {
    "code" : "01157536000188",
    "display" : "MUNICIPIO DE IPORA"
  },
  {
    "code" : "02451938000153",
    "display" : "MUNICIPAL DE ITABERAI"
  },
  {
    "code" : "27744150000166",
    "display" : "MUNICIPIO DE IBATIBA"
  },
  {
    "code" : "95587770000199",
    "display" : "PREFEITURA MUNICIPAL DE RIO BONITO DO IGUACU"
  },
  {
    "code" : "76002641000147",
    "display" : "MUNICIPIO DE RIO NEGRO"
  },
  {
    "code" : "76920834000187",
    "display" : "PREFEITURA MUNICIPAL DE SALTO DO ITARARE"
  },
  {
    "code" : "76105543000135",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DOS PINHAIS"
  },
  {
    "code" : "76975259000110",
    "display" : "PM DE SAO PEDRO DO PARANA"
  },
  {
    "code" : "27165588000190",
    "display" : "MUNICIPIO DE CACHOEIRO DE ITAPEMIRIM"
  },
  {
    "code" : "22934889000117",
    "display" : "PREFEITURA MUNICIPAL DE NOVA LIMA"
  },
  {
    "code" : "18306662000150",
    "display" : "PREFEITURA MUNICIPAL DE ARCOS"
  },
  {
    "code" : "18504167000155",
    "display" : "PREFEITURA MUNICIPAL DE MANTENA"
  },
  {
    "code" : "46523080000160",
    "display" : "PREFEITURA MUNICIPAL DE FRANCO DA ROCHA"
  },
  {
    "code" : "96291141008598",
    "display" : "PENITENCIARIA DE FRANCO DA ROCHA III"
  },
  {
    "code" : "46319000000150",
    "display" : "PREFEITURA MUNICIPAL DE GUARULHOS"
  },
  {
    "code" : "53415717000160",
    "display" : "PREFEITURA MUNICIPAL DE OURINHOS"
  },
  {
    "code" : "26388330000190",
    "display" : "NUCLEO REGIONAL DE HEMOTERAPIA DE ITUIUTABA"
  },
  {
    "code" : "18457218000135",
    "display" : "PREFEITURA MUNICIPAL DE ITUIUTABA"
  },
  {
    "code" : "82777301000190",
    "display" : "PREFEITURA MUNICIPAL DE LAGES"
  },
  {
    "code" : "92963560000160",
    "display" : "PREFEITURA MUNICIPAL DE PORTO ALEGRE"
  },
  {
    "code" : "02367597000132",
    "display" : "PREFEITURA MUNICIPAL DE ALVORADA DO NORTE"
  },
  {
    "code" : "01067073000163",
    "display" : "PREFEITURA DE AMORINOPOLIS"
  },
  {
    "code" : "02262368000153",
    "display" : "PREFEITURA MUNICIPAL DE ANICUNS"
  },
  {
    "code" : "23773183000183",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "02267698000131",
    "display" : "PREFEITURA MUNICIPAL DE MOSSAMEDES"
  },
  {
    "code" : "14218952000190",
    "display" : "MUNICIPIO DE QUEIMADAS"
  },
  {
    "code" : "27165737000110",
    "display" : "PREFEITURA MUNICIPAL DE BAIXO GUANDU"
  },
  {
    "code" : "27174135000120",
    "display" : "PREFEITURA MUNICIPAL DE GUACUI"
  },
  {
    "code" : "02601314000175",
    "display" : "MUNICIPIO DE PIRIPIRI SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "07891666000126",
    "display" : "MUNICIPIO DE ALTO SANTO"
  },
  {
    "code" : "08939944000130",
    "display" : "MUNICIPIO DE AGUIAR"
  },
  {
    "code" : "08898124000148",
    "display" : "MUNICIPIO DE MAMANGUAPE"
  },
  {
    "code" : "14222574000119",
    "display" : "MUNICIPIO DE CONCEICAO DO JACUIPE"
  },
  {
    "code" : "02722566000152",
    "display" : "CONSORCIO PUBLICO DA REGIAO POLO SUL CIM POLO SUL"
  },
  {
    "code" : "05139464000105",
    "display" : "PREFEITURA MUNICIPAL DE ALMEIRIM"
  },
  {
    "code" : "08365900000144",
    "display" : "MUNICIPIO DE MONTE ALEGRE"
  },
  {
    "code" : "07547821000191",
    "display" : "MUNICIPIO DE ACARAU"
  },
  {
    "code" : "13915640000173",
    "display" : "MUNICIPIO DE CURACA"
  },
  {
    "code" : "01612539000164",
    "display" : "MUNICIPIO DE ARAGUANA"
  },
  {
    "code" : "07387343000108",
    "display" : "MUNICIPIO DE BATURITE"
  },
  {
    "code" : "08899940000338",
    "display" : "MUNICIPIO DE RIO TINTO"
  },
  {
    "code" : "13717517000148",
    "display" : "PREFEITURA MUNICIPAL DE MORRO DO CHAPEU"
  },
  {
    "code" : "46523056000121",
    "display" : "PREFEITURA MUNICIPAL DE SUZANO"
  },
  {
    "code" : "94702818000108",
    "display" : "MUNICIPIO DE CANDIOTA"
  },
  {
    "code" : "07598600000142",
    "display" : "CENTRO DE REFERENCIA A SAUDE DA MULHER"
  },
  {
    "code" : "12755971000120",
    "display" : "PREFEITURA DE SERRA DO MEL"
  },
  {
    "code" : "46425229000179",
    "display" : "AGUAI PREFEITURA"
  },
  {
    "code" : "16444143000122",
    "display" : "MUNICIPIO DE PONTO NOVO"
  },
  {
    "code" : "18468033000126",
    "display" : "MUNICIPIO DE PATROCINIO"
  },
  {
    "code" : "13843842000157",
    "display" : "MUNICIPIO DE CONCEICAO DO COITE"
  },
  {
    "code" : "05490420000117",
    "display" : "PREFEITURA MUNICIPAL DE SAO FELIX DE BALSAS"
  },
  {
    "code" : "05105135000135",
    "display" : "PREFEITURA MUNICIPAL DE MOJU"
  },
  {
    "code" : "18278051000145",
    "display" : "MUNICIPIO DE PARACATU"
  },
  {
    "code" : "02506012000118",
    "display" : "MUNICIPIO DE GOIANAPOLIS"
  },
  {
    "code" : "25141524000123",
    "display" : "CEO JARDIM AMERICA"
  },
  {
    "code" : "13927801000572",
    "display" : "MUNICIPIO DE SALVADOR"
  },
  {
    "code" : "04279238000159",
    "display" : "MUNICIPIO DE JARU"
  },
  {
    "code" : "01612163000198",
    "display" : "PREFEITURA MUNICIPAL DE PICARRA"
  },
  {
    "code" : "14105225000117",
    "display" : "MUNICIPIO DE PARATINGA"
  },
  {
    "code" : "29138351000145",
    "display" : "MUNICIPIO DE MAGE"
  },
  {
    "code" : "02618132000107",
    "display" : "CIM POLINORTE"
  },
  {
    "code" : "01616670000108",
    "display" : "PREFEITURA MUNICIPAL DE SAO PATRICIO"
  },
  {
    "code" : "02321115000103",
    "display" : "NUCLEO DE VIGILANCIA EM SAUDE DE CORREGO DO OURO"
  },
  {
    "code" : "03507530000119",
    "display" : "ACADEMIA DA SAUDE DE CHAPADA DOS GUIMARAES"
  },
  {
    "code" : "05487631000109",
    "display" : "SECRETARIA DE ESTADO DE JUSTICA E SEGURANCA PUBLICA"
  },
  {
    "code" : "76995430000152",
    "display" : "MUNICIPIO DE ITAPEJARA DOESTE"
  },
  {
    "code" : "10150076000157",
    "display" : "MUNICIPIO DE ITAQUITINGA"
  },
  {
    "code" : "01612525000140",
    "display" : "PREFEITURA MUNICIPAL DE BURITICUPU"
  },
  {
    "code" : "11294303000180",
    "display" : "MUNICIPIO DE ESCADA"
  },
  {
    "code" : "01297115000152",
    "display" : "MUNICIPIO DE ITAINOPOLIS SECRETARIA DE SAUDE"
  },
  {
    "code" : "13691811000128",
    "display" : "PREFEITURA MUNICIPAL DE CASA NOVA"
  },
  {
    "code" : "65042855000120",
    "display" : "MUNICIPIO DE POTIM"
  },
  {
    "code" : "83102525000165",
    "display" : "PRONTO SOCORRO MUNICIPAL"
  },
  {
    "code" : "01273946000194",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "88566872000162",
    "display" : "PREFEITURA MUNICIPAL DE RIO GRANDE"
  },
  {
    "code" : "05119854000105",
    "display" : "PREFEITURA MUNICIPAL DE AFUA"
  },
  {
    "code" : "46578530000112",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO DE TOLEDO SP"
  },
  {
    "code" : "06113682000125",
    "display" : "MUNICIPAL DE COLINAS"
  },
  {
    "code" : "08882524000165",
    "display" : "MUNICIPIO DE SANTA TERESINHA"
  },
  {
    "code" : "13807870000119",
    "display" : "PREFEITURA MUNICIPAL DE SANTALUZ"
  },
  {
    "code" : "27165745000167",
    "display" : "MUNICIPIO DE BARRA DE SAO FRANCISCO"
  },
  {
    "code" : "75095679000149",
    "display" : "UNIVERSIDADE FEDERAL DO PARANA"
  },
  {
    "code" : "01612319000130",
    "display" : "MUNICIPIO DE MILAGRES DO MARANHAO"
  },
  {
    "code" : "46523155000103",
    "display" : "PREFEITURA MUNICIPAL DE JUQUITIBA"
  },
  {
    "code" : "12200259000165",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "07566516000147",
    "display" : "CENTRAL DE REGULACAO DE MARCO"
  },
  {
    "code" : "83102640000130",
    "display" : "MUNICIPIO DE ITUPORANGA"
  },
  {
    "code" : "46482840000139",
    "display" : "PREFEITURA MUNICIPAL DE CARAGUATATUBA"
  },
  {
    "code" : "13937131000141",
    "display" : "BAHIA SECRETARIA DE SAUDE DO ESTADO"
  },
  {
    "code" : "11636961000103",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE REDE URGENCIA NORTE MINAS"
  },
  {
    "code" : "01612355000102",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PORTO REAL"
  },
  {
    "code" : "03155926000144",
    "display" : "MUNICIPIO DE DOURADOS"
  },
  {
    "code" : "14235253000159",
    "display" : "MUNICIPIO DE UBATA"
  },
  {
    "code" : "27167428000180",
    "display" : "MUNICIPIO DE NOVA VENECIA"
  },
  {
    "code" : "46177531000155",
    "display" : "MUNICIPIO DE PRAIA GRANDE"
  },
  {
    "code" : "24363590000185",
    "display" : "MUNICIPIO DE RUBELITA"
  },
  {
    "code" : "27167477000112",
    "display" : "PREFEITURA MUNICIPAL DE SAO MATEUS"
  },
  {
    "code" : "03347101000121",
    "display" : "PREFEITURA MUNICIPAL DE RONDONOPOLIS"
  },
  {
    "code" : "27165208000117",
    "display" : "PREFEITURA MUNICIPAL DE IBIRACU"
  },
  {
    "code" : "82892340000139",
    "display" : "MUNICIPIO DE SAO BONIFACIO"
  },
  {
    "code" : "01595320000102",
    "display" : "PREFEITURA MUNICIPAL DE BANNACH"
  },
  {
    "code" : "01608820000123",
    "display" : "REGULACAO MUNICIPAL DE SAUDE DE PAINEL"
  },
  {
    "code" : "83102442000176",
    "display" : "PREFEITURA MUNICIPAL DE WITMARSUM"
  },
  {
    "code" : "01123678000124",
    "display" : "PREFEITURA MUNICIPAL DE NOVA VENEZA"
  },
  {
    "code" : "07000268000172",
    "display" : "PREFEITURA MUNICIPAL DE ACAILANDIA"
  },
  {
    "code" : "13699404000167",
    "display" : "SEC DE ADM PENITENCIARIA E RESSOCIALIZACAO SEAP"
  },
  {
    "code" : "02321891000103",
    "display" : "PREFEITURA MUNICIPAL DE IVOLANDIA"
  },
  {
    "code" : "18242784000120",
    "display" : "MUNICIPIO DE MACHADO"
  },
  {
    "code" : "00204125000133",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "92401561000110",
    "display" : "PREFEITURA MUNICIPAL DE JAQUIRANA"
  },
  {
    "code" : "13245568000114",
    "display" : "MUNICIPIO DE JABORANDI"
  },
  {
    "code" : "83009886000161",
    "display" : "UNIDADE DE SAUDE ARCY ROMANO"
  },
  {
    "code" : "87613188000121",
    "display" : "PREFEITURA MUNICIPAL DE TRES PASSOS"
  },
  {
    "code" : "01613319000155",
    "display" : "MUNICIPIO DE CURUA"
  },
  {
    "code" : "05196563000110",
    "display" : "MUNICIPIO DE BUJARU"
  },
  {
    "code" : "07954571000104",
    "display" : "SECRETARIA DA SAUDE DO ESTADO DO CEARA"
  },
  {
    "code" : "13128855000144",
    "display" : "PREFEITURA MUNICIPAL DE SAO CRISTOVAO"
  },
  {
    "code" : "16752446000102",
    "display" : "PREFEITURA MUNICIPAL DE CONGONHAS"
  },
  {
    "code" : "01169416000109",
    "display" : "PREFEITURA MUNICIPAL DE LUZIANIA"
  },
  {
    "code" : "76205814000124",
    "display" : "MUNICIPIO DE MARECHAL CANDIDO RONDON"
  },
  {
    "code" : "01612326000132",
    "display" : "PREFEITURA MUNICIPAL DE ALTO ALEGRE DO MARANHAO"
  },
  {
    "code" : "07658917000127",
    "display" : "PREF POTENGI"
  },
  {
    "code" : "18602045000100",
    "display" : "MUNICIPIO DE RIO PARANAIBA"
  },
  {
    "code" : "04213779000184",
    "display" : "MUNICIPIO DE CAPAO DO CIPO"
  },
  {
    "code" : "42498717000155",
    "display" : "SECRETARIA DE ESTADO DE SAUDE DO RIO DE JANEIRO"
  },
  {
    "code" : "06104863000195",
    "display" : "MUNICIPIO DE CODO"
  },
  {
    "code" : "76175884000187",
    "display" : "MUNICIPIO DE PONTA GROSSA"
  },
  {
    "code" : "82926551000145",
    "display" : "CENTRAL DE REGULACAO"
  },
  {
    "code" : "07598683000170",
    "display" : "MUNICIPIO DE MERUOCA"
  },
  {
    "code" : "45276128000110",
    "display" : "PEFEITURA MUNICIPAL DE ARARAQUARA"
  },
  {
    "code" : "46523270000188",
    "display" : "PREFEITURA MUNICIPAL DE MOGI DAS CRUZES"
  },
  {
    "code" : "18116160000166",
    "display" : "PREFEITURA MUNICIPAL DE PARAOPEBA"
  },
  {
    "code" : "02186708000104",
    "display" : "PREFEITURA MUNICIPAL DE BOM JARDIM DE GOIAS"
  },
  {
    "code" : "76381854000127",
    "display" : "PREFEITURA MUNICIPAL DE CRUZEIRO DO OESTE"
  },
  {
    "code" : "83102764000115",
    "display" : "PREFEITURA MUNICIPAL DE TIMBO"
  },
  {
    "code" : "11354180000126",
    "display" : "MUNICIPIO DE SAO JOSE DO EGITO"
  },
  {
    "code" : "11043312000107",
    "display" : "MUNICIPIO DE MIRANDIBA"
  },
  {
    "code" : "11361250000173",
    "display" : "PREFEITURA MUNICIPAL DE SERRITA"
  },
  {
    "code" : "07623069000110",
    "display" : "MUNICIPIO DE URUBURETAMA"
  },
  {
    "code" : "11040888000102",
    "display" : "PREFEITURA MUNICIPAL DE GRANITO"
  },
  {
    "code" : "88427018000115",
    "display" : "PREFEITURA MUNICIPAL DE TAVARES"
  },
  {
    "code" : "17894064000186",
    "display" : "PREFEITURA MUNICIPAL DE DELFINOPOLIS"
  },
  {
    "code" : "07667926000184",
    "display" : "MUNICIPIO DE URUOCA"
  },
  {
    "code" : "46374500000194",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "00394544003362",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA YANOMAMI"
  },
  {
    "code" : "01612572000194",
    "display" : "PREFEITURA MUNICIPAL"
  },
  {
    "code" : "02737969000175",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "94444403000173",
    "display" : "MUNUCIPIO DE SAO MARTINHO DA SERRA"
  },
  {
    "code" : "10091536000113",
    "display" : "PREFEITURA MUNICIPAL DE CARUARU"
  },
  {
    "code" : "83102251000104",
    "display" : "SAMU DE POMERODE"
  },
  {
    "code" : "90256652000184",
    "display" : "PREFEITURA MUNICIPAL DE IMBE"
  },
  {
    "code" : "46523064000178",
    "display" : "PREFEITURA MUNICIPAL DE CAIEIRAS"
  },
  {
    "code" : "10377679000196",
    "display" : "MUNICIPIO DE JABOATAO DOS GUARARAPES"
  },
  {
    "code" : "88414552000197",
    "display" : "UBS DR MARIO CONCEICAO PEREIRA DA SILVA"
  },
  {
    "code" : "87612891000115",
    "display" : "MUNICIPIO DE PLANALTO"
  },
  {
    "code" : "46634309000134",
    "display" : "PREFEITURA MUNICIPAL DE PARANAPANEMA"
  },
  {
    "code" : "12225546000120",
    "display" : "MUNICIPIO DE PIRANHAS"
  },
  {
    "code" : "88847082000155",
    "display" : "MUNICIPIO DE GRAMADO"
  },
  {
    "code" : "45228319000107",
    "display" : "MUNICIPIO DE CRAVINHOS"
  },
  {
    "code" : "01135904000197",
    "display" : "PREFEITURA MUNICIPAL DE RIALMA"
  },
  {
    "code" : "04278818000121",
    "display" : "UNIDADE BASICA DE SAUDE RURAL ANGELA VALE DOS SANTOS"
  },
  {
    "code" : "06117071000155",
    "display" : "PREFEITURA MUNICIPAL DE BURITI"
  },
  {
    "code" : "46523049000120",
    "display" : "SERVICO DE VERIFICACAO DE OBITO SVO"
  },
  {
    "code" : "87572079000103",
    "display" : "PREFEITURA DE SAO VICENTE DO SUL"
  },
  {
    "code" : "11044906000124",
    "display" : "MUNICIPIO DE SANHARO"
  },
  {
    "code" : "23555279000175",
    "display" : "PREF M CHOROZINHO"
  },
  {
    "code" : "07891682000119",
    "display" : "MUNICIPIO DE TABULEIRO DO NORTE"
  },
  {
    "code" : "76911676000107",
    "display" : "POSTO DE SAUDE REIANOPOLIS"
  },
  {
    "code" : "01763606000141",
    "display" : "MUNICIPIO DE IPAMERI"
  },
  {
    "code" : "46609731000130",
    "display" : "PREFEITURA MUNICIPAL DE PALMEIRA D OESTE"
  },
  {
    "code" : "12207536000161",
    "display" : "MUNICIPIO DE GIRAU DO PONCIANO"
  },
  {
    "code" : "45369220000125",
    "display" : "CENTRO DE ODONTOLOGICA SAO SIMAO"
  },
  {
    "code" : "14105183000114",
    "display" : "MUNICIPIO DE BOM JESUS DA LAPA"
  },
  {
    "code" : "14117329000141",
    "display" : "FUNDO MUNICIPAL DE CAMPO ALEGRE DE LOURDES"
  },
  {
    "code" : "37942539000170",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE APARECIDA DE GOIANIA"
  },
  {
    "code" : "18303156000107",
    "display" : "MUNICIPIO DE CONCEICAO DO MATO DENTRO"
  },
  {
    "code" : "76175934000126",
    "display" : "PREFEITURA MUNICIPAL DE IPIRANGA"
  },
  {
    "code" : "46523122000163",
    "display" : "MUNICIPIO DE TABOAO DA SERRA"
  },
  {
    "code" : "82892324000146",
    "display" : "CENTRAL DE ABASTECIMENTO FARMACEUTICO CAF"
  },
  {
    "code" : "01224716000135",
    "display" : "PREFEITURA MUNICIPAL DE TOCANTINOPOLIS"
  },
  {
    "code" : "07587975000107",
    "display" : "CENTRO DE ATENCAO PSICOSSOCIAL DO CRATO AD"
  },
  {
    "code" : "04513362000137",
    "display" : "PREFEITURA MUNICIPAL DE SENA MADUREIRA"
  },
  {
    "code" : "10358190000177",
    "display" : "MUNICIPIO DE PETROLINA"
  },
  {
    "code" : "05351614000131",
    "display" : "PREFEITURA MUNCIPAL DE DE SAO CAETANO DE ODIVELAS"
  },
  {
    "code" : "00394544004334",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "46634564000187",
    "display" : "MUNICIPIO DE TATUI"
  },
  {
    "code" : "27165620000137",
    "display" : "MUNICIPIO DE ATILIO VIVACQUA"
  },
  {
    "code" : "01612675000154",
    "display" : "MUNICIPIO DE PACARAIMA"
  },
  {
    "code" : "18348748000145",
    "display" : "MUNICIPIO DE ITINGA"
  },
  {
    "code" : "00394700000108",
    "display" : "UNIDADE BASICA DE SAUDE N 5 SOBRADINHO"
  },
  {
    "code" : "76206499000150",
    "display" : "MUNICIPIO DE SAO MIGUEL DO IGUACU"
  },
  {
    "code" : "10249241000122",
    "display" : "MUNICIPIO DE SAO GERALDO DO ARAGUAIA"
  },
  {
    "code" : "14109763000180",
    "display" : "PREFEITURA MUNICIPAL DE CAMACARI"
  },
  {
    "code" : "29138294000102",
    "display" : "MUNICIPIO DE PARACAMBI"
  },
  {
    "code" : "29179454000153",
    "display" : "ACADEMIA DA SAUDE DE RIO DAS FLORES"
  },
  {
    "code" : "60123049000163",
    "display" : "PREFEITURA MUNICIPAL DE TAQUARIVAI"
  },
  {
    "code" : "03155751000175",
    "display" : "PREFEITURA MUNICIPAL DE FATIMA DO SUL"
  },
  {
    "code" : "76206606000140",
    "display" : "MUNICIPIO DE FOZ DO IGUACU"
  },
  {
    "code" : "18334268000125",
    "display" : "PREFEITURA MUNICIPAL DE CARATINGA"
  },
  {
    "code" : "07725138000105",
    "display" : "PRFEITURA MUNICIPAL DE SANTA QUITERIA"
  },
  {
    "code" : "05054929000117",
    "display" : "SECRETARIA DE ESTADO DE SAUDE PUBLICA"
  },
  {
    "code" : "01614441000146",
    "display" : "PREFEITURA MUNICIPAL DE JENIPAPO DOS VIEIRAS"
  },
  {
    "code" : "12981841000106",
    "display" : "CURRIAS NOVOS SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "45767829000152",
    "display" : "MUNICIPIO DE CACONDE"
  },
  {
    "code" : "05853163000130",
    "display" : "MUNICIPIO DE MARABA"
  },
  {
    "code" : "13111679000138",
    "display" : "PREFEITURA MUNICIPAL DE NEOPOLIS"
  },
  {
    "code" : "01612651000103",
    "display" : "MUNICIPIO DE GADO BRAVO"
  },
  {
    "code" : "16930299000113",
    "display" : "ACADEMIA DE SAUDE BAIRRO COHAB"
  },
  {
    "code" : "29138278000705",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "12250908000132",
    "display" : "PREFEITURA MUNICIPAL DE DOIS RIACHOS"
  },
  {
    "code" : "83211391000110",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS DO ARAGUAIA"
  },
  {
    "code" : "04628020000162",
    "display" : "UNIDADE BASICA DE SAUDE FLUVIAL DR OSWALDO PALHARES"
  },
  {
    "code" : "08106510000150",
    "display" : "MUNICIPIO DE CRUZETA"
  },
  {
    "code" : "13672597000162",
    "display" : "MUNICIPIO DE ILHEUS"
  },
  {
    "code" : "19875046000182",
    "display" : "PREFEITURA MUNICIPAL DE CORONEL FABRICIANO"
  },
  {
    "code" : "13108089000156",
    "display" : "PREFEITURA MUN DE SIMAO DIAS"
  },
  {
    "code" : "07736390000101",
    "display" : "PREFEITURA MUNICIPAL DE MOMBACA"
  },
  {
    "code" : "10091544000160",
    "display" : "PREFEITURA MUNICIPAL DE JATAUBA"
  },
  {
    "code" : "01179647000195",
    "display" : "MUNICIPIO DE PIRACANJUBA"
  },
  {
    "code" : "12511093000106",
    "display" : "MUNICIPIO DE SANTA LUZIA DO PARUA"
  },
  {
    "code" : "11049830000120",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE GRAVATA"
  },
  {
    "code" : "11361243000171",
    "display" : "PREFEITURA MUNICIPAL DE SALGUEIRO"
  },
  {
    "code" : "29468055000102",
    "display" : "SMS RIO CF JOSE NEVES AP 40"
  },
  {
    "code" : "00394544003281",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "08926263000138",
    "display" : "MUNICIPIO DE ALAGOINHA"
  },
  {
    "code" : "46195079000154",
    "display" : "MUNICIPIO DE JAHU"
  },
  {
    "code" : "05522917000170",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "87990800000185",
    "display" : "MUNICIPIO DE CACHOEIRINHA"
  },
  {
    "code" : "76244961000103",
    "display" : "MUNICIPIO DE IBIPORA"
  },
  {
    "code" : "01616520000196",
    "display" : "PREFEITURA MUNICIPAL DE AGUAS LINDAS DE GOIAS"
  },
  {
    "code" : "34626440000170",
    "display" : "UNIDADE BASICA DE SAUDE DO KM 22"
  },
  {
    "code" : "29138385000806",
    "display" : "MUNICIPIO DE PARAIBA DO SUL"
  },
  {
    "code" : "04197166000109",
    "display" : "PREFEITURA MUNICIPAL DE MANICORE"
  },
  {
    "code" : "08778029000100",
    "display" : "MUNICIPIO DE ARACAGI"
  },
  {
    "code" : "01612387000108",
    "display" : "MUNICIPIO DE ZORTEA"
  },
  {
    "code" : "18314609000109",
    "display" : "UNIDADE DE SAUDE DA FAMILIA GIRASSOL"
  },
  {
    "code" : "29138393000186",
    "display" : "MUNICIPIO DE SAPUCAIA"
  },
  {
    "code" : "04144150000120",
    "display" : "PREFEITURA MUNICIPAL DE XINGUARA"
  },
  {
    "code" : "08916645000180",
    "display" : "PREFEITURA MUNICIPAL DE CONDE"
  },
  {
    "code" : "08786865000137",
    "display" : "MUNICIPIO DE MULUNGU"
  },
  {
    "code" : "08868937000195",
    "display" : "MUNICIPIO DE SERRA REDONDA"
  },
  {
    "code" : "01634272000106",
    "display" : "PREFEITURA MUNICIPAL DE BONOPOLIS"
  },
  {
    "code" : "05171947000189",
    "display" : "MUNICIPIO DE MAGALHAES BARATA"
  },
  {
    "code" : "02034458000197",
    "display" : "MUNICIPIO DE CORRENTE SECRETARIA DE SAUDE"
  },
  {
    "code" : "01067081000100",
    "display" : "MUNICIPIO DE ARUANA"
  },
  {
    "code" : "04628335000100",
    "display" : "MUNICIPIO DE ALVARAES"
  },
  {
    "code" : "18194076000160",
    "display" : "FARMACIA DE TODOS"
  },
  {
    "code" : "08260663000157",
    "display" : "MUNICIPIO DE CAMARAGIBE"
  },
  {
    "code" : "36388023000162",
    "display" : "SECRETARIA DE ESTADO DA JUSTICA"
  },
  {
    "code" : "46634242000138",
    "display" : "MUNICIPIO DE APIAI"
  },
  {
    "code" : "05105143000181",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO DA BOA VISTA"
  },
  {
    "code" : "17694845000127",
    "display" : "PREFEITURA MUNICIPAL DE AUGUSTO DE LIMA"
  },
  {
    "code" : "76950096000110",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE UBIRATA"
  },
  {
    "code" : "08942229000157",
    "display" : "VIGILANCIA EM SAUDE"
  },
  {
    "code" : "12200275000158",
    "display" : "PREFEITURA DE MARECHAL DEODORO"
  },
  {
    "code" : "08365017000154",
    "display" : "PREFEITURA MUNICIPAL DE CANGUARETAMA"
  },
  {
    "code" : "08085417000106",
    "display" : "MUNICIPIO DE SAO RAFAEL"
  },
  {
    "code" : "76017466000161",
    "display" : "PREFEITURA MUNICIPAL DE MATINHOS"
  },
  {
    "code" : "05182233000680",
    "display" : "MUNICIPIO DE SANTAREM"
  },
  {
    "code" : "11040854000118",
    "display" : "MUNICIPIO DE ARARIPINA"
  },
  {
    "code" : "44480283000191",
    "display" : "FUNDACAO CENTRO DE ATENDIMENTO SOCIOEDUCATIVO AO ADOLESCENTE"
  },
  {
    "code" : "14239578000100",
    "display" : "MUNICIPIO DE VITORIA DA CONQUISTA"
  },
  {
    "code" : "45195963000126",
    "display" : "MUNICIPIO DE AREIAS"
  },
  {
    "code" : "01612624000122",
    "display" : "MUNICIPIO DE CACHOEIRA GRANDE"
  },
  {
    "code" : "00114819000180",
    "display" : "PREFEITURA MUNICIPAL DE SILVANOPOLIS"
  },
  {
    "code" : "01613732000110",
    "display" : "PREFEITURA MUNICIPAL DE SANTA FILOMENA"
  },
  {
    "code" : "08881666000108",
    "display" : "MUNICIPIO DE SALGADINHO"
  },
  {
    "code" : "11343902000147",
    "display" : "MUNICIPIO DE GAMELEIRA"
  },
  {
    "code" : "82916818000113",
    "display" : "MUNICIPIO DE CRICIUMA"
  },
  {
    "code" : "41479569000169",
    "display" : "MUNICIPIO DE ROSARIO"
  },
  {
    "code" : "06424618000165",
    "display" : "MUNICIPIO DE TIMBIRAS"
  },
  {
    "code" : "06268076000189",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E SANEAMENTO"
  },
  {
    "code" : "02647303000126",
    "display" : "PREFEITURA MUNICIPAL DE PILAR DE GOIAS"
  },
  {
    "code" : "16695025000197",
    "display" : "POLICIA MILITAR DO ESTADO DE MINAS GERAIS"
  },
  {
    "code" : "83102533000101",
    "display" : "FUNDO MUNICIPAL DE SAUDE DO MUNICIPIO DE PAPANDUVA"
  },
  {
    "code" : "33331604000170",
    "display" : "FUNDO MUNICIPAL DA SAUDE"
  },
  {
    "code" : "76247378000156",
    "display" : "MUNICIPIO DE UMUARAMA"
  },
  {
    "code" : "00394544005144",
    "display" : "DSEI AMAPA E NORTE DO PARA"
  },
  {
    "code" : "13118591000148",
    "display" : "PREFEITURA MUN DE TELHA"
  },
  {
    "code" : "03983632000100",
    "display" : "AGENCIA ESTADUAL DE ADMINISTRACAO DO SISTEMA PENITENCIARIO"
  },
  {
    "code" : "01856060000173",
    "display" : "MUNICIPIO DE LANDRI SALES SECRETARIA DE SAUDE"
  },
  {
    "code" : "13676309000148",
    "display" : "MUNICIPIO DE TANHACU"
  },
  {
    "code" : "01607627000178",
    "display" : "ACADEMIA DE SAUDE DE GOIOXIM"
  },
  {
    "code" : "06190243000116",
    "display" : "MUNICIPIO DE MONCAO"
  },
  {
    "code" : "06003636000173",
    "display" : "PREFEITURA MUNICIPAL DE PACO DO LUMIAR"
  },
  {
    "code" : "03575875000100",
    "display" : "MUNICIPIO DE IVINHEMA"
  },
  {
    "code" : "84306455000120",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "02973240000106",
    "display" : "ESTADO DO MARANHAO SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "92956077000158",
    "display" : "FUNDACAO DE ATENDIMENTO SOCIO EDUCATIVO DO RIO GRANDE DO SUL"
  },
  {
    "code" : "75326066000175",
    "display" : "MUNICIPIO DE OTACILIO COSTA"
  },
  {
    "code" : "08309536000103",
    "display" : "MUNICIPIO DE JOAO CAMARA"
  },
  {
    "code" : "01612342000125",
    "display" : "MUNICIPIO CENTRAL DO MARANHAO"
  },
  {
    "code" : "01615653000148",
    "display" : "PREFEITURA MUNICIPAL DE POCO DANTAS"
  },
  {
    "code" : "01612366000184",
    "display" : "MUNICIPIO DE RIACHAO DO POCO"
  },
  {
    "code" : "12198719000168",
    "display" : "ACADEMIA DA SAUDE LENDRO JORGE DA SILVA SITIO OITIZEIRO"
  },
  {
    "code" : "83334672000160",
    "display" : "PREFEITURA MUNICIPAL DE ULIANOPOLIS"
  },
  {
    "code" : "83102293000145",
    "display" : "PREFEITURA MUNICIPAL DE CAMBORIU"
  },
  {
    "code" : "18313817000185",
    "display" : "MUNICIPIO DE PARA DE MINAS"
  },
  {
    "code" : "10565000000192",
    "display" : "MUNICIPIO DO RECIFE"
  },
  {
    "code" : "12247946000136",
    "display" : "PREFEITURA MUNICIPAL DE JAPARATINGA"
  },
  {
    "code" : "10111631000131",
    "display" : "MUNICIPIO DE SAO JOSE DA COROA GRANDE"
  },
  {
    "code" : "88000914000101",
    "display" : "MUNICIPIO DE VIAMAO"
  },
  {
    "code" : "01742414000159",
    "display" : "SECRETARIA DE ESTADO DA ASSISTENCIA SOCIAL SEAS"
  },
  {
    "code" : "04241980000175",
    "display" : "PREFEITURA MUNICIPAL DE ITACOATIARA"
  },
  {
    "code" : "12198693000158",
    "display" : "PREFEITURA MUNICIPAL DE ARAPIRACA"
  },
  {
    "code" : "87612768000102",
    "display" : "PREFEITURA MUNICIPAL DE FONTOURA XAVIER"
  },
  {
    "code" : "17813026000151",
    "display" : "CISDESTE"
  },
  {
    "code" : "87712212000180",
    "display" : "MUNICIPIO DE RONDINHA"
  },
  {
    "code" : "97229181000164",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEPE"
  },
  {
    "code" : "01612818000128",
    "display" : "PREFEITURA MUNICIPAL DE BARRA DO OURO"
  },
  {
    "code" : "06082820000156",
    "display" : "PREFEITURA MUNICIPAL DE CAXIAS"
  },
  {
    "code" : "87613105000102",
    "display" : "PREFEITURA MUNICIPAL DE SANTO AUGUSTO"
  },
  {
    "code" : "01223916000173",
    "display" : "PREFEITURA MUNICIPAL DE JARAGUA"
  },
  {
    "code" : "23478597000180",
    "display" : "PREFEITURA MUNICIPAL DE BARROQUINHA"
  },
  {
    "code" : "07982036000167",
    "display" : "PREFEITURA MUNICIPAL DE CRATEUS"
  },
  {
    "code" : "05421300000168",
    "display" : "MUNICIPIO DE SAO FELIX DO XINGU"
  },
  {
    "code" : "10564953000136",
    "display" : "FUNDACAO DE HEMATOLOGIA E HEMOTERAPIA DE PERNAMBUCO HEMOPE"
  },
  {
    "code" : "12207528000115",
    "display" : "MUNICIPIO DE FEIRA GRANDE"
  },
  {
    "code" : "13761705000173",
    "display" : "MUNICIPIO DE MUCURI"
  },
  {
    "code" : "01266058000144",
    "display" : "PREFEITURA MUNICIPAL DE BURITIS"
  },
  {
    "code" : "13831441000187",
    "display" : "PREFEITURA DE SAO SEBASTIAO DO PASSE"
  },
  {
    "code" : "13696257000171",
    "display" : "PREFEITURA MUNICIAPL DE SAPEACU"
  },
  {
    "code" : "06553564000138",
    "display" : "SECRETARIA ESTADUAL DE SAUDE DO PIAUI"
  },
  {
    "code" : "13857701000193",
    "display" : "MUNICIPIO DE IBICUI"
  },
  {
    "code" : "13866843000117",
    "display" : "MUNICIPIO DE ITATIM"
  },
  {
    "code" : "18414615000120",
    "display" : "PREFEITURA MUNICIPAL DE COMERCINHO"
  },
  {
    "code" : "04190765000192",
    "display" : "PREFEITURA MUNICIPAL DE EIRUNEPE"
  },
  {
    "code" : "05070404000175",
    "display" : "MUNICIPIO DE CONCEICAO DO ARAGUAIA"
  },
  {
    "code" : "06014351000138",
    "display" : "PREFEITURA MUNICIPAL DE BACABAL"
  },
  {
    "code" : "45152139000199",
    "display" : "PREFEITURA MUNICIPAL DE NOVO HORIZONTE"
  },
  {
    "code" : "44573087000161",
    "display" : "UNIDADE DE VIGILANCIA DE ZOONOSES"
  },
  {
    "code" : "75771303000107",
    "display" : "CAPS I INTERMUNICIPAL MARILANDIA DO SUL"
  },
  {
    "code" : "92406206000134",
    "display" : "NASF III VANINI"
  },
  {
    "code" : "00394544009484",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA CUIABA"
  },
  {
    "code" : "01761167000138",
    "display" : "SAMU 192 SMS DE CAMPO ALEGRE DO FIDALGO"
  },
  {
    "code" : "08144784000133",
    "display" : "PREFEITURA MUNICIPAL DE NOVA CRUZ"
  },
  {
    "code" : "06469837000160",
    "display" : "PREFEITURA MUNICIPAL DE CAJARI"
  },
  {
    "code" : "11256062000185",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "44428506000171",
    "display" : "PREFEITURA MUNICIPAL DE ANDRADINA"
  },
  {
    "code" : "44531788000138",
    "display" : "PREFEITURA MUNICIPAL DE LINS"
  },
  {
    "code" : "55293427000117",
    "display" : "LABORATORIO DE ANALISES CLINICAS DE PRESIDENTE EPITACIO"
  },
  {
    "code" : "46599809000182",
    "display" : "PREFEITURA MUNICIPAL DE VOTUPORANGA"
  },
  {
    "code" : "75654566000136",
    "display" : "POLO DE ACADEMIA DA SAUDE"
  },
  {
    "code" : "87297982000103",
    "display" : "MUNICIPIO DE LAJEADO"
  },
  {
    "code" : "01612616000186",
    "display" : "PREFEITURA MUNICIPAL DE TANQUE DO PIAUI"
  },
  {
    "code" : "00394544010733",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA BAHIA"
  },
  {
    "code" : "18414599000175",
    "display" : "PREFEITURA MUNICIPAL DE CACHOEIRA DE PAJEU"
  },
  {
    "code" : "18241356000182",
    "display" : "PREFEITURA MUNICIPAL DE PRATAPOLIS"
  },
  {
    "code" : "46352746000165",
    "display" : "PREFEITURA MUNICIPAL DE BRAGANCA PAULISTA"
  },
  {
    "code" : "45189305000121",
    "display" : "MUNICIPIO DE CACAPAVA"
  },
  {
    "code" : "51104552000180",
    "display" : "PREFEITURA MUNICIPAL DE GUARACAI"
  },
  {
    "code" : "45138070000149",
    "display" : "PREFEITURA MUNICIPAL DE SANTA FE DO SUL"
  },
  {
    "code" : "46523239000147",
    "display" : "PREFEITURA DO MUNICIPIO DE SAO BERNARDO DO CAMPO"
  },
  {
    "code" : "04269848000171",
    "display" : "CLINICA BRASIMED LTDA"
  },
  {
    "code" : "76282656000106",
    "display" : "PREFEITURA DO MUNICIPIO DE MARINGA"
  },
  {
    "code" : "01613853000161",
    "display" : "POLO ACADEMIA DA SAUDE DE BRUNOPOLIS"
  },
  {
    "code" : "88756929000196",
    "display" : "PREFEITURA MUNICIPAL DE CAMBARA DO SUL"
  },
  {
    "code" : "87613410000196",
    "display" : "PREFEITURA MUNICIPAL DE GETULIO VARGAS"
  },
  {
    "code" : "01832476000151",
    "display" : "PREFEITURA MUNICIPAL DE GOIATINS"
  },
  {
    "code" : "87613030000151",
    "display" : "PREFEITURA MUNICIPAL DE GUARANI DAS MISSOES"
  },
  {
    "code" : "90895905000160",
    "display" : "PREFEITURA MUNICIPAL DE MONTENEGRO"
  },
  {
    "code" : "39485412000102",
    "display" : "MUNICIPIO DE QUEIMADOS"
  },
  {
    "code" : "89650121000192",
    "display" : "PREFEITURA MUNICIPAL DE JOIA"
  },
  {
    "code" : "00394544005225",
    "display" : "DISTRITO SANITARIO ESPECIAL KAIAPO DO PARA"
  },
  {
    "code" : "24851453000190",
    "display" : "PREFEITURA MUNICIPAL DE BARROLANDIA"
  },
  {
    "code" : "01612374000120",
    "display" : "PREFEITURA MUNICIPAL DE BODO"
  },
  {
    "code" : "11390971000101",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "45131885000104",
    "display" : "PREFEITURA MUNICIPAL DE JALES"
  },
  {
    "code" : "45731650000145",
    "display" : "PREFEITURA MUNICIPAL DE PIRASSUNUNGA"
  },
  {
    "code" : "77857183000190",
    "display" : "MUNICIPIO DE GUAIRA"
  },
  {
    "code" : "88577416000118",
    "display" : "MUNICIPIO DE CANOAS"
  },
  {
    "code" : "92399211000167",
    "display" : "PREFEITURA MUNICIPAL DE TRINDADE DO SUL"
  },
  {
    "code" : "11601227000109",
    "display" : "C Z SERVICOS MEDICOS SS"
  },
  {
    "code" : "24772154000160",
    "display" : "PREFEITURA MUNICIPAL DE CASTANHEIRA"
  },
  {
    "code" : "04628533000173",
    "display" : "PREFEITURA MUNICIPAL DE IRANDUBA"
  },
  {
    "code" : "83268011000184",
    "display" : "MUNICIPIO DE IPIXUNA DO PARA"
  },
  {
    "code" : "01837393000155",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "06554232000178",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE MONTE ALEGRE DO PIAUI"
  },
  {
    "code" : "12465068000125",
    "display" : "PREFEITURA MUNICIPAL DE ERERE"
  },
  {
    "code" : "14234850000169",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BARRA DO ROCHA"
  },
  {
    "code" : "10293074000117",
    "display" : "MUNICIPIO DO BOM JARDIM"
  },
  {
    "code" : "13701651000150",
    "display" : "MUNICIPIO DE IPIAU"
  },
  {
    "code" : "13891130000103",
    "display" : "MUNICIPIO DE VERA CRUZ"
  },
  {
    "code" : "18132167000171",
    "display" : "PREFEITURA MUNICIPAL DE ARAPONGA"
  },
  {
    "code" : "01613126000102",
    "display" : "PREFEITURA MUNICIPAL DE BUGRE"
  },
  {
    "code" : "01613073000111",
    "display" : "PREFEITURA MUNICIPAL DE DIVISA ALEGRE"
  },
  {
    "code" : "17754151000138",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SAO GONCALO DO RIO PRETO"
  },
  {
    "code" : "19876424000142",
    "display" : "PREFEITURA MUNICIPAL DE IPATINGA"
  },
  {
    "code" : "83102228000110",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "06158455000116",
    "display" : "PREFEITURA MUNICIPAL DE IMPERATRIZ"
  },
  {
    "code" : "88743604000179",
    "display" : "MUNICIPIO DE CHARQUEADAS"
  },
  {
    "code" : "83009894000108",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS"
  },
  {
    "code" : "04221486000149",
    "display" : "VIGILANCIA EPIDEMIOLOGICA"
  },
  {
    "code" : "00394544003524",
    "display" : "DSEI KAYAPO MT"
  },
  {
    "code" : "01138122000101",
    "display" : "F M S DE SAUDE DE CRISTALINA"
  },
  {
    "code" : "24996969000122",
    "display" : "MUNICIPIO DE SETE LAGOAS"
  },
  {
    "code" : "27167311000104",
    "display" : "FUNDO MUNICIPAL DE APOIO A SAUDE"
  },
  {
    "code" : "27165687000171",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "46523262000131",
    "display" : "PREFEITURA MUNICIPAL DE GUARAREMA"
  },
  {
    "code" : "46634085000160",
    "display" : "FARMACIA MUNICIPAL DE IPERO"
  },
  {
    "code" : "46582185000190",
    "display" : "PREFEITURA DE JACUPIRANGA"
  },
  {
    "code" : "01254422000156",
    "display" : "MUNICIPIO DE SAO FRANCISCO DO GUAPORE"
  },
  {
    "code" : "63786990000155",
    "display" : "PREFEITURA MUNICIPAL DE VALE DO PARAISO"
  },
  {
    "code" : "04011805000191",
    "display" : "PREFEITURA MUNICIPAL DE TABATINGA"
  },
  {
    "code" : "01612999000192",
    "display" : "PREFEITURA MUNICIPAL DE TRACUATEUA"
  },
  {
    "code" : "05505334000130",
    "display" : "PREFEITURA MUNICIPAL DE GUIMARAES"
  },
  {
    "code" : "84012012000126",
    "display" : "ESTADO DE RORAIMA"
  },
  {
    "code" : "08096570000139",
    "display" : "PREFEITURA MUNICIPAL DE CAICO"
  },
  {
    "code" : "04056198000186",
    "display" : "MUNICIPIO DE MUCAJAI"
  },
  {
    "code" : "06439988000176",
    "display" : "PREFEITUTA MUNICIPAL DE VIANA"
  },
  {
    "code" : "01612681000101",
    "display" : "MUNICIPIO DE UIRAMUTA"
  },
  {
    "code" : "05149109000109",
    "display" : "PREFEITURA MUNICIPAL DE CAPITAO POCO"
  },
  {
    "code" : "10168235000140",
    "display" : "PREFEITURA MUNICIPAL DE VICENCIA"
  },
  {
    "code" : "02628917000160",
    "display" : "PREFEITURA MUNICIPAL DE JUAZEIRO DO NORTE"
  },
  {
    "code" : "25141318000113",
    "display" : "MUNICIPIO DE GOIAS"
  },
  {
    "code" : "01915313000132",
    "display" : "PREFEITURA MUNICIPAL DE FAZENDA NOVA"
  },
  {
    "code" : "02321917000113",
    "display" : "PREFEITURA MUNICIPAL DE FIRMINOPOLIS"
  },
  {
    "code" : "01740497000147",
    "display" : "PREFEITURA MUNICIPAL DE FLORES DE GOIAS"
  },
  {
    "code" : "19718360000151",
    "display" : "MUNICIPIO DE CONSELHEIRO LAFAIETE"
  },
  {
    "code" : "18299446000124",
    "display" : "PREFEITURA MUNICIPAL DE ITABIRA"
  },
  {
    "code" : "18338186000159",
    "display" : "PREFEITURA MUNICIPAL DE LIMA DUARTE"
  },
  {
    "code" : "08778755000123",
    "display" : "PREFEITURA MUNICIPAL DE ARARA"
  },
  {
    "code" : "29116902000170",
    "display" : "MUNICIPIO DE SAO JOAO DA BARRA"
  },
  {
    "code" : "08809444000184",
    "display" : "MUNICIPIO DE GURINHEM"
  },
  {
    "code" : "09073685000170",
    "display" : "MUNICIPIO DE GURJAO"
  },
  {
    "code" : "08943268000179",
    "display" : "PREFEITURA MUNICIPAL DE IBIARA"
  },
  {
    "code" : "08883969000160",
    "display" : "PREFEITURA MUNICIPAL DE IMACULADA"
  },
  {
    "code" : "13094446000174",
    "display" : "PREFEITURA MUN DE NOSSA SENHORA DAS DORES"
  },
  {
    "code" : "18715516002474",
    "display" : "SECRETARIA DE ESTADO DA SAUDE DE MINAS GERAIS"
  },
  {
    "code" : "11718406000120",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ARACAJU"
  },
  {
    "code" : "13128780000878",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ARACAJU"
  },
  {
    "code" : "28741080000155",
    "display" : "PREFEITURA MUNICIPAL DE ITABORAI"
  },
  {
    "code" : "13714803000150",
    "display" : "PREFEITURA MUNICIPAL DE IBIPEBA"
  },
  {
    "code" : "01613031000180",
    "display" : "MUNICIPIO DE RORAINOPOLIS"
  },
  {
    "code" : "18392530000198",
    "display" : "PREFEITURA MUNICIPAL DE MANHUMIRIM"
  },
  {
    "code" : "18385104000127",
    "display" : "PREFEITURA MUNICIPAL DE MATIPO"
  },
  {
    "code" : "18348086000103",
    "display" : "PREFEITURA MUNICIPAL DE MUTUM"
  },
  {
    "code" : "18668376000134",
    "display" : "PREFEITURA MUNICIPAL DE MONTE BELO"
  },
  {
    "code" : "18239624000121",
    "display" : "PREFEITURA MUNICIPAL DE COQUEIRAL"
  },
  {
    "code" : "44881449000181",
    "display" : "PREFEITURA MUNICIPAL DE JUNQUEIROPOLIS"
  },
  {
    "code" : "54801121000161",
    "display" : "PREFEITURA MUNICIPAL DE PIRAPOZINHO"
  },
  {
    "code" : "44547313000130",
    "display" : "PREFEITURA MUNICIPAL DE QUATA"
  },
  {
    "code" : "18026013000103",
    "display" : "PREFEITURA MUNICIPAL DE WENCESLAU BRAZ"
  },
  {
    "code" : "54279666000150",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANASTACIO"
  },
  {
    "code" : "19391945000100",
    "display" : "PREFEITURA MUNICIPAL SANTA BARBARA"
  },
  {
    "code" : "18094805000107",
    "display" : "PREFEITURA MUNICIPAL DE CIPOTANEA"
  },
  {
    "code" : "36488419000181",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ARRAIAL DO CABO"
  },
  {
    "code" : "82777301000433",
    "display" : "PREFEITURA MUNICIPAL DE LAGES"
  },
  {
    "code" : "19942895000101",
    "display" : "PREF MUN DE ARAPUA"
  },
  {
    "code" : "18083659000114",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE JEQUITINHONHA"
  },
  {
    "code" : "18602102000142",
    "display" : "PREF MUN DE MATUTINA"
  },
  {
    "code" : "24851511000185",
    "display" : "PREFEITURA MUNICIPAL DE PALMAS"
  },
  {
    "code" : "92411115000197",
    "display" : "PREFEITURA MUNICIPAL DE DOIS IRMAOS DAS MISSOES"
  },
  {
    "code" : "20597480000127",
    "display" : "PREF MUN DE UNAI"
  },
  {
    "code" : "25222118000195",
    "display" : "PREFEITURA MUNICIPAL DE RIACHINHO"
  },
  {
    "code" : "18125161000177",
    "display" : "MUNICIPIO DE UNAI"
  },
  {
    "code" : "18404749000160",
    "display" : "PREFEITURA MUNICIPAL DE AGUAS FORMOSAS"
  },
  {
    "code" : "17700758000135",
    "display" : "PREFEITURA MUNICIPAL DE BERILO"
  },
  {
    "code" : "46523163000150",
    "display" : "PREFEITURA MUNICIPAL DE MAIRIPORA"
  },
  {
    "code" : "19229921000159",
    "display" : "PREFEITURA MUNICIPAL DE CAPELINHA"
  },
  {
    "code" : "18404848000141",
    "display" : "PREFEITURA MUNICIPAL DE CARAI"
  },
  {
    "code" : "11361227000189",
    "display" : "PREFEITURA MUNICIPA DE MOREILANDIA"
  },
  {
    "code" : "06582449000191",
    "display" : "MUNICIPIO DE AMONTADA"
  },
  {
    "code" : "18404954000125",
    "display" : "PREFEITURA MUNICIPAL DE FRONTEIRAS DOS VALES"
  },
  {
    "code" : "18404756000161",
    "display" : "PREFEITURA MUNICIPAL DE ITAIPE"
  },
  {
    "code" : "18404863000190",
    "display" : "PREFEITURA MUNICIPAL DE LADAINHA"
  },
  {
    "code" : "18188219000121",
    "display" : "PREFEITURA MUNICIPAL DE SAO LOURENCO"
  },
  {
    "code" : "18008920000111",
    "display" : "PREFEITURA MUNICIPAL DE SAO THOME DAS LETRAS"
  },
  {
    "code" : "18008854000180",
    "display" : "PREFEITURA MUNICIPAL DE SERITINGA"
  },
  {
    "code" : "18008912000175",
    "display" : "PREFEITURA MUNICIPAL DE SERRANOS"
  },
  {
    "code" : "17955535000119",
    "display" : "PREFEITURA MUNICIPAL DE TRES CORACOES"
  },
  {
    "code" : "18137927000133",
    "display" : "PREFEITURA MUNICIPAL DE VISCONDE DO RIO BRANCO"
  },
  {
    "code" : "18414581000173",
    "display" : "MUNICIPIO DE AGUAS VERMELHAS"
  },
  {
    "code" : "18349894000195",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ALMENARA"
  },
  {
    "code" : "18457291000107",
    "display" : "PREFEITURA MUNICIPAL DE CAMPINA VERDE"
  },
  {
    "code" : "18457200000133",
    "display" : "PREFEITURA MUNCIPAL DE CANAPOLIS"
  },
  {
    "code" : "18457234000128",
    "display" : "PREFEITURA MUNICIPAL DE CAPINOPOLIS"
  },
  {
    "code" : "06354476000107",
    "display" : "GERENCIA DE DESENVOLVIMENTO HUMANO"
  },
  {
    "code" : "18307512000160",
    "display" : "PREFEITURA MUNICIPAL DE VIRGINOPOLIS"
  },
  {
    "code" : "34670976000193",
    "display" : "PREFEITURA MUNICIPAL DE CUMARU DO NORTE"
  },
  {
    "code" : "18241752000100",
    "display" : "PREFEITURA MUNICIPAL DE ALPINOPOLIS"
  },
  {
    "code" : "04873618000117",
    "display" : "PREFEITURA MUNICIPAL DE VISEU"
  },
  {
    "code" : "18260497000142",
    "display" : "PREFEITURA MUNICIPAL DE CENTRALINA MG"
  },
  {
    "code" : "18301010000122",
    "display" : "PREFEITURA MUNICIPAL DE DORES DO INDAIA"
  },
  {
    "code" : "18301028000124",
    "display" : "PREFEITURA MUNICIPAL DE ESTRELA DO INDAIA"
  },
  {
    "code" : "13939816000127",
    "display" : "PREFEITURA MUNICIPAL DE CARACARAI"
  },
  {
    "code" : "45301264000113",
    "display" : "PREFEITURA MUNICIPAL DE MOGI GUACU"
  },
  {
    "code" : "04804212000182",
    "display" : "PREFEITURA MUNICIPAL DE PINDARE MIRIM"
  },
  {
    "code" : "04653408000113",
    "display" : "MUNICIPIO DE CARACARAI"
  },
  {
    "code" : "26989350053660",
    "display" : "FUNDACAO NACIONAL DE SAUDE"
  },
  {
    "code" : "01788082000143",
    "display" : "MUNICIPIO DE EDEIA"
  },
  {
    "code" : "00394544009646",
    "display" : "MS DISTRITO SANITARIO ESPECIAL INDIGENA"
  },
  {
    "code" : "24891418000102",
    "display" : "PREFEITURA MUNICIPAL DE SAO ROMAO"
  },
  {
    "code" : "13107180000157",
    "display" : "PREFEITURA MUNICIPAL DE RIACHAO DO DANTAS"
  },
  {
    "code" : "88830609000139",
    "display" : "PREFEITURA MUNICIPAL DE CAXIAS DO SUL"
  },
  {
    "code" : "18295303000144",
    "display" : "PREFEITURA MUNICIPAL DE MARIANA"
  },
  {
    "code" : "01615420000145",
    "display" : "PREFEITURA MUNICIPAL DE MARTINS SOARES"
  },
  {
    "code" : "23555196000186",
    "display" : "MUNICIPIO DE HORIZONTE"
  },
  {
    "code" : "18017392000167",
    "display" : "MUNICIPIO DE JANAUBA"
  },
  {
    "code" : "46444790000103",
    "display" : "PREFEITURA MUNICIPAL DE JOAO RAMALHO"
  },
  {
    "code" : "44919066000155",
    "display" : "PREFEITURA MUNICIPAL DE SANTA MERCEDES"
  },
  {
    "code" : "95954442000183",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO ITAPERIU"
  },
  {
    "code" : "01614538000159",
    "display" : "PREFEITURA MUNICIPAL DE UNIAO DO SUL"
  },
  {
    "code" : "08931506000126",
    "display" : "PREFEITURA MUNICIPAL DE UMUARMA"
  },
  {
    "code" : "44763928000101",
    "display" : "ASSOCIACAO DE PAIS E AMIGOS DOS EXCEPCIONAIS DE MOCOCA"
  },
  {
    "code" : "07655269000155",
    "display" : "PREFEITURA MUNICIPAL DE MAURITI"
  },
  {
    "code" : "01593752000176",
    "display" : "PREFEITURA MUNICIPAL DE NATALANDIA"
  },
  {
    "code" : "01609942000134",
    "display" : "PREF MUN DE URUANA DE MINAS"
  },
  {
    "code" : "01608511000153",
    "display" : "PREFEITURA MUNICIPAL DE ARICANDUVA"
  },
  {
    "code" : "18404905000192",
    "display" : "PREFEITURA MUNICIPAL DE CAMPANARIO"
  },
  {
    "code" : "05121991000184",
    "display" : "PREFEITURA MUNICIPAL DE CASTANHAL"
  },
  {
    "code" : "07569205000131",
    "display" : "PREFEITURA MUNICIPAL DE GUARACIABA DO NORTE"
  },
  {
    "code" : "12207452000128",
    "display" : "PREFEITURA MUNICIPAL DE TRAIPU"
  },
  {
    "code" : "89848949000150",
    "display" : "FARMACIA MUNICIPAL"
  },
  {
    "code" : "07523186000102",
    "display" : "PREF M IBIAPINA"
  },
  {
    "code" : "25209156000108",
    "display" : "PREFEITURA MUNICIPAL DE PEDRAS DE MARIA DA CRUZ"
  },
  {
    "code" : "08944084000123",
    "display" : "MUNICIPIO DE EMAS"
  },
  {
    "code" : "01567601000143",
    "display" : "UNIVERSIDADE FEDERAL DE GOIAS"
  },
  {
    "code" : "12350153000148",
    "display" : "MUNICIPIO DE AGUA BRANCA"
  },
  {
    "code" : "76020452000105",
    "display" : "PREFEITURA MUNICIPAL DA LAPA"
  },
  {
    "code" : "87613071000148",
    "display" : "MUNICIPIO DE SANTO ANGELO"
  },
  {
    "code" : "01168145000169",
    "display" : "PREFEITURA MUNICIPAL DE PIRANHAS"
  },
  {
    "code" : "18602060000140",
    "display" : "MUNICIPIO DE PRESIDENTE OLEGARIO"
  },
  {
    "code" : "44733608000109",
    "display" : "MUNICIPIO DE INDAIATUBA"
  },
  {
    "code" : "29172467000109",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "46522983000127",
    "display" : "MUNICIPIO DE SANTANA DE PARNAIBA"
  },
  {
    "code" : "13988308000139",
    "display" : "MUNICIPIO DE SENHOR DO BONFIM"
  },
  {
    "code" : "00394544005063",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "18132449000179",
    "display" : "PREFEITURA MUNICIPAL DE VICOSA SMS"
  },
  {
    "code" : "15389588000194",
    "display" : "PREFEITURA MUNICIPAL DE SAO GABRIEL DO OESTE"
  },
  {
    "code" : "07623077000167",
    "display" : "MUNICIPIO DE ITAPIPOCA"
  },
  {
    "code" : "43358647000100",
    "display" : "MEDIAL SAUDE SA"
  },
  {
    "code" : "87613022000105",
    "display" : "PREFEITURA MUNICIPAL DE SAO LUIZ GONZAGA"
  },
  {
    "code" : "87592861000194",
    "display" : "PREFEITURA MUNICIPAL DE SOBRADINHO"
  },
  {
    "code" : "03434792000109",
    "display" : "MUNICIPIO DE PONTA PORA"
  },
  {
    "code" : "04508933000145",
    "display" : "MUNICIPIO DE BRASILEIA"
  },
  {
    "code" : "04215178000100",
    "display" : "MUNICIPIO DE LAGOA SANTA"
  },
  {
    "code" : "16298614000131",
    "display" : "MUNICIPIO DE BANZAE"
  },
  {
    "code" : "06988976000109",
    "display" : "MUNICIPIO DE MAGALHAES DE ALMEIDA"
  },
  {
    "code" : "08158800000147",
    "display" : "MUNICIO DE JACANA"
  },
  {
    "code" : "13913371000106",
    "display" : "MUNICIPIO DE MIRANGABA"
  },
  {
    "code" : "08889297000108",
    "display" : "MUNICIPIO DE NOVA OLINDA"
  },
  {
    "code" : "18428839000190",
    "display" : "MUNICIPIO DE UBERABA"
  },
  {
    "code" : "10150043000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE GOIANA"
  },
  {
    "code" : "12200168000120",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "27174093000127",
    "display" : "PREFEITURA MUNICIPAL DA SERRA"
  },
  {
    "code" : "13220150000152",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE REDE DE URGENCIA MACRO NOR"
  },
  {
    "code" : "44855443000130",
    "display" : "PREFEITURA MUNICIPAL DE MARTINOPOLIS"
  },
  {
    "code" : "01067255000134",
    "display" : "CENTRO DE REABILITACAO"
  },
  {
    "code" : "18307439000127",
    "display" : "PREFEITURA MUNICIPAL DE GUANHAES"
  },
  {
    "code" : "81478133000170",
    "display" : "PREFEITURA MUNICIPAL DE PEROLA"
  },
  {
    "code" : "01610134000197",
    "display" : "PREFEITURA MUNICIPAL DE CIDELANDIA"
  },
  {
    "code" : "18428854000139",
    "display" : "MUNICIPIO DE CONCEICAO DAS ALAGOAS"
  },
  {
    "code" : "01612491000194",
    "display" : "MUNICIPIO DE MIRAVANIA"
  },
  {
    "code" : "14222566000172",
    "display" : "FUNDO MUNICIPAL DE SAUDE SANTO AMARO"
  },
  {
    "code" : "40893778000191",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DO CARRO"
  },
  {
    "code" : "03501574000131",
    "display" : "PREFEITURA MUNICIPAL DE SIDROLANDIA"
  },
  {
    "code" : "06119945000103",
    "display" : "MUNICIPIO DE MATA ROMA"
  },
  {
    "code" : "18431312001359",
    "display" : "MUNICIPIO DE UBERLANDIA"
  },
  {
    "code" : "04888111000137",
    "display" : "PREFEITURA MUNICIPAL DE CHAVES"
  },
  {
    "code" : "27165547000101",
    "display" : "PREFEITURA MUNICIPAL DE VIANA"
  },
  {
    "code" : "76402882000183",
    "display" : "PREFEITURA MUNICIPAL DE JANIOPOLIS"
  },
  {
    "code" : "18295311000190",
    "display" : "PREFEITURA MUNICIPAL DE DIOGO DE VASCONCELOS"
  },
  {
    "code" : "05133863000150",
    "display" : "PREFEITURA MUNICIPAL DE SOURE"
  },
  {
    "code" : "04876538000115",
    "display" : "PREFEITURA MUNICIPAL DE BAGRE"
  },
  {
    "code" : "13119961000161",
    "display" : "PREFEITURA MUN DE CAPELA"
  },
  {
    "code" : "18349902000101",
    "display" : "MUNICIPIO DE BANDEIRA"
  },
  {
    "code" : "06553739000298",
    "display" : "MUNICIPIO DE INHUMA"
  },
  {
    "code" : "01611137000145",
    "display" : "PREFEITURA MUNICIPAL DE GOIANA"
  },
  {
    "code" : "76208479000118",
    "display" : "MUNICIPIO DE ASSIS CHATEAUBRIAND"
  },
  {
    "code" : "02394765000189",
    "display" : "MUNICIPIO DE PARAUNA"
  },
  {
    "code" : "00394544004091",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "18428946000119",
    "display" : "MUNICIPIO DE VERISSIMO"
  },
  {
    "code" : "88254891000153",
    "display" : "MUNICIPIO DE DOIS IRMAOS"
  },
  {
    "code" : "46523015000135",
    "display" : "PREFEITURA MUNICIPAL DE BARUERI"
  },
  {
    "code" : "76175892000123",
    "display" : "PREFEITURA MUNICIPAL DE IMBITUVA"
  },
  {
    "code" : "11049822000183",
    "display" : "MUNICIPIO DE MORENO"
  },
  {
    "code" : "76205673000140",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "05171699000176",
    "display" : "PREFEITURA MUNICIPAL DE SANTA IZABEL DO PARA"
  },
  {
    "code" : "22981153000108",
    "display" : "MUNICIPIO DE SAO JOAO DE PIRABAS"
  },
  {
    "code" : "92891035000186",
    "display" : "MUNICIPIO DE GARRUCHOS"
  },
  {
    "code" : "18715409000150",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANTA LUZIA"
  },
  {
    "code" : "00394544009999",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA TOCANTINS"
  },
  {
    "code" : "37622164000160",
    "display" : "PREFEITURA MUNICIPAL DE UIRAPURU"
  },
  {
    "code" : "06554984000139",
    "display" : "MUNICIPIO DE AROAZES"
  },
  {
    "code" : "08002404000126",
    "display" : "MUNICIPIO DE BOM JESUS"
  },
  {
    "code" : "01612865000171",
    "display" : "MUNICIPIO DE SAO ROQUE DO CANAA"
  },
  {
    "code" : "46444063000138",
    "display" : "MUNICIPIO DE SOCORRO"
  },
  {
    "code" : "13908710000166",
    "display" : "MUNICIPIO DE PINDOBACU"
  },
  {
    "code" : "45735552000186",
    "display" : "UBS SAO JOAO DOS PINHEIROS"
  },
  {
    "code" : "83102699000128",
    "display" : "MUNICIPIO DE PRESIDENTE NEREU"
  },
  {
    "code" : "04059671000189",
    "display" : "MUNICIPIO DE MANCIO LIMA"
  },
  {
    "code" : "13818018000147",
    "display" : "MUNICIPIO DE MASCOTE"
  },
  {
    "code" : "13830336000123",
    "display" : "MUNICIPIO DE CANDEIAS"
  },
  {
    "code" : "13696521000177",
    "display" : "PREFEITURA MUNICIPAL DE ACAJUTIBA"
  },
  {
    "code" : "23444748000189",
    "display" : "PREFEITURA MUNICIPAL DE QUIXADA"
  },
  {
    "code" : "14757157000170",
    "display" : "MUNICIPIO DE ITANAGRA"
  },
  {
    "code" : "75370148000117",
    "display" : "MUNICIPIO DE PEABIRU"
  },
  {
    "code" : "45780103000150",
    "display" : "MUNICIPIO DE JUNDIAI"
  },
  {
    "code" : "06229538000159",
    "display" : "MUNICIPIO DE LORETO"
  },
  {
    "code" : "18080283000194",
    "display" : "CENTRO INTEGRADO DE ESPECIALIDADES DE DOM CAVATI"
  },
  {
    "code" : "15479751000100",
    "display" : "MUNICIPIO DE DOURADINA"
  },
  {
    "code" : "95640132000194",
    "display" : "MUNICIPIO DE RANCHO ALEGRE D OESTE"
  },
  {
    "code" : "01614112000103",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE BELTERRA"
  },
  {
    "code" : "28636579000950",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SAO GONCALO"
  },
  {
    "code" : "05149117000155",
    "display" : "MUNICIPAL DE IGARAP ACU"
  },
  {
    "code" : "87613667000148",
    "display" : "FARMACIA PUBLICA"
  },
  {
    "code" : "11294402000162",
    "display" : "MUNICIPIO DO CABO DE SANTO AGOSTINHO"
  },
  {
    "code" : "94707494000192",
    "display" : "MUNICIPIO DE PRESIDENTE LUCENA"
  },
  {
    "code" : "11358116000113",
    "display" : "PREFEITURA MUNICIPAL DE SERTANIA"
  },
  {
    "code" : "03681582000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE RIO BRILHANTE MS"
  },
  {
    "code" : "10347466000111",
    "display" : "PREFEITURA MUNICIPAL DE FLORES"
  },
  {
    "code" : "11368966000100",
    "display" : "PREFEITURA MUNICIPAL DE IGUARACI"
  },
  {
    "code" : "28920999000106",
    "display" : "PREFEITURA MUNICIPAL DE PORCIUNCULA"
  },
  {
    "code" : "29138328000908",
    "display" : "MUNICIPIO DE DUQUE DE CAXIAS"
  },
  {
    "code" : "72887078000180",
    "display" : "MUNICIPIO DE VERA CRUZ"
  },
  {
    "code" : "01126143000107",
    "display" : "MUNICIPIO DE CAMPOS BELOS"
  },
  {
    "code" : "13131982000100",
    "display" : "PREFEITURA MUNICIOAL DE PORTO DA FOLHA"
  },
  {
    "code" : "83074302000131",
    "display" : "PREFEITURA MUNICIPAL DE CACADOR"
  },
  {
    "code" : "46179958000192",
    "display" : "PREFEITURA MUNICIPAL DE CANDIDO MOTA"
  },
  {
    "code" : "10215176000114",
    "display" : "MUNICIPIO DE PANELAS"
  },
  {
    "code" : "04380507000179",
    "display" : "MUNICIPIO DE OURO PRETO DO OESTE"
  },
  {
    "code" : "34626416000131",
    "display" : "MUNICIPIO DE NOVO REPARTIMENTO"
  },
  {
    "code" : "10222297000193",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE RUROPOLIS"
  },
  {
    "code" : "16886871000194",
    "display" : "MUNICIPIO DE ITAMARANDIBA"
  },
  {
    "code" : "82814260000165",
    "display" : "MUNICIPIO DE IPIRA"
  },
  {
    "code" : "04876413000195",
    "display" : "PREFEITURA MUNICIPAL DE OEIRAS DO PARA"
  },
  {
    "code" : "04885197000144",
    "display" : "SECRETARIA MUNICIPAL DA SAUDE FORTALEZA"
  },
  {
    "code" : "04202280000171",
    "display" : "PREFEITURA MUNICIPAL DE NOVA NAZARE"
  },
  {
    "code" : "90836693000140",
    "display" : "PREFEITURA MUNICIPAL DE CAPAO DA CANOA"
  },
  {
    "code" : "90836701000158",
    "display" : "PREFEITURA MUNICIPAL PALMARES DO SUL"
  },
  {
    "code" : "01613338000181",
    "display" : "PREFEITURA MUNICIPAL DE FLORESTA DO ARAGUAIA"
  },
  {
    "code" : "37421112000126",
    "display" : "PREFEITURA MUNICIPAL DE FORTALEZA DO TABOCAO"
  },
  {
    "code" : "44660397000113",
    "display" : "MUNICIPIO DE CORUMBATAI"
  },
  {
    "code" : "10249381000109",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANTA MARIA DAS BARREIRAS"
  },
  {
    "code" : "09070624000150",
    "display" : "PREFEITURA MUNICIPAL DE CAICARA"
  },
  {
    "code" : "10106227000170",
    "display" : "MUNICIPIO DE PEDRA"
  },
  {
    "code" : "01612888000186",
    "display" : "CENTRAL DE REGULACAO DE ACESSO"
  },
  {
    "code" : "06554430000131",
    "display" : "ACADEMIA DA SAUDE SAO VICENTE DE PAULA"
  },
  {
    "code" : "18404780000109",
    "display" : "PREFEITURA MUNICIPAL DE TEOFILO OTONI"
  },
  {
    "code" : "18128223000102",
    "display" : "MUNICIPIO DE TOCANTINS"
  },
  {
    "code" : "18712141000100",
    "display" : "PREFEITURA MUNICIPAL DE TURVOLANDIA"
  },
  {
    "code" : "82548983000160",
    "display" : "POLO ACADEMIA DE SAUDE MUNICIPAL TURVO"
  },
  {
    "code" : "66229543000193",
    "display" : "PREFEITURA MUNICIPAL DE IPABA"
  },
  {
    "code" : "05421110000140",
    "display" : "MUNICIPIO DE SENADOR JOSE PORFIRIO"
  },
  {
    "code" : "27174119000137",
    "display" : "MUNICIPIO DE MIMOSO DO SUL"
  },
  {
    "code" : "47492806000108",
    "display" : "PREFEITURA MUNICIPAL DE CUBATAO"
  },
  {
    "code" : "82951245000169",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "46523247000193",
    "display" : "PREFEITURA DO MUNICIPIO DE DIADEMA"
  },
  {
    "code" : "02861127000120",
    "display" : "MUNICIPIO DE BATALHA SECRETARIA MUNICIPAL DE SAUDE E SANEAME"
  },
  {
    "code" : "09067562000127",
    "display" : "PREFEITURA MUNICIPAL DE CATOLE DO ROCHA"
  },
  {
    "code" : "13786520000113",
    "display" : "MUNICIPIO DE MEDEIROS NETO"
  },
  {
    "code" : "87613626000151",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA VERMELHA"
  },
  {
    "code" : "44558856000152",
    "display" : "PREFEITURA MUNICIPAL DE PROMISSAO"
  },
  {
    "code" : "01612367000129",
    "display" : "PREFEITURA MUNICIPAL DE QUATIPURU"
  },
  {
    "code" : "01898631000132",
    "display" : "MUNICIPIO DE ASSUNCAO DO PIAUI SECRETARIA MUNICIPAL DE SAUD"
  },
  {
    "code" : "05572405000118",
    "display" : "VIGILANCIA EM SAUDE DO TRABALHADOR"
  },
  {
    "code" : "76958974000144",
    "display" : "PREFEITURA MUNICIPAL DE SABAUDIA"
  },
  {
    "code" : "46668596000101",
    "display" : "PREFEITURA MUNICIPAL DE CRUZEIRO"
  },
  {
    "code" : "13674817000197",
    "display" : "MUNICIPIO DE LIVRAMENTO DE NOSSA SENHORA"
  },
  {
    "code" : "23245806000145",
    "display" : "MUNICIPIO DE PASSA QUATRO"
  },
  {
    "code" : "03156999000150",
    "display" : "PREFEITURA MUNICIPAL DE ITAPORA"
  },
  {
    "code" : "01612473000102",
    "display" : "LABORATORIO DE ANALISES CLINICAS MUNICIPAL"
  },
  {
    "code" : "37465283000157",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CARMEM"
  },
  {
    "code" : "03238912000194",
    "display" : "UNIDADE AMBULATORIAL DE REABILITACAO DE NOVA CANAA DO NORTE"
  },
  {
    "code" : "92450998000144",
    "display" : "PREFEITURA MUNICIPAL DE MULITERNO"
  },
  {
    "code" : "87613519000123",
    "display" : "PREFEITURA MUNICIPAL DE NAO ME TOQUE"
  },
  {
    "code" : "03452299000103",
    "display" : "PREFEITURA MUNICIPAL DE AQUIDAUANA"
  },
  {
    "code" : "83102301000153",
    "display" : "PREFEITURA MUNICIPAL DE ILHOTA"
  },
  {
    "code" : "76208826000102",
    "display" : "PREFEITURA MUNICIPAL DE CORBELIA"
  },
  {
    "code" : "76995455000156",
    "display" : "PREFEITURA MUNICIPAL DE CORONLE VIVIDA"
  },
  {
    "code" : "80888662000189",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "95589230000144",
    "display" : "PM CRUZEIRO DO IGUACU"
  },
  {
    "code" : "06089668000133",
    "display" : "MUNICIPIO DE SAO JOAO DOS PATOS"
  },
  {
    "code" : "79361028000104",
    "display" : "SECRETARIA MUNICIPAL DA SAUDE DE JOINVILLE"
  },
  {
    "code" : "75793786000140",
    "display" : "CLINICA ODONTOLOGICA MUNICIPAL"
  },
  {
    "code" : "06116461000100",
    "display" : "PREFEITURA MUNICIPAL DE ANPAURUS"
  },
  {
    "code" : "59854927000131",
    "display" : "MUNICIPIO DE MONCOES"
  },
  {
    "code" : "53221701000117",
    "display" : "PREFEITURA MUNICIPAL DE MONTE APRAZIVEL"
  },
  {
    "code" : "45145414000147",
    "display" : "PREFEITURA MUNICIPAL DE NEVES PAULISTA"
  },
  {
    "code" : "45146271000198",
    "display" : "PREFEITURA MUNICIPAL DE NHANDEARA"
  },
  {
    "code" : "13692736000110",
    "display" : "MUNICIPAL DE SENTO SE"
  },
  {
    "code" : "75732057000184",
    "display" : "PREFEITURA MUNICIPAL DE CAMBE"
  },
  {
    "code" : "95993028000183",
    "display" : "PREFEITURA MUNICIPAL DE IPUACU"
  },
  {
    "code" : "82814575000102",
    "display" : "PREFEITURA MUNICIPAL DE IPUMIRIM"
  },
  {
    "code" : "83102558000105",
    "display" : "PREFEITURA MUNICIPAL DE IRINEOPOLIS"
  },
  {
    "code" : "10559943000102",
    "display" : "PREFEITURA MUNICIPAL DE ARABUTA"
  },
  {
    "code" : "36388445000138",
    "display" : "PREFEITURA MUNICIPAL DE SANTA MARIA DE JETIBA"
  },
  {
    "code" : "17749912000163",
    "display" : "CENTRO DE SAUDE DO CAJURU"
  },
  {
    "code" : "18557553000105",
    "display" : "PREFEITURA MUNICIPAL DE RITAPOLIS"
  },
  {
    "code" : "01615371000140",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CRUZ DE MINAS"
  },
  {
    "code" : "18557595000146",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DOURADA"
  },
  {
    "code" : "00007401000173",
    "display" : "PREFEITURA MUNICIPAL DE PALMEIROPOLIS"
  },
  {
    "code" : "04034583000637",
    "display" : "MUNICIPIO DE RIO BRANCO"
  },
  {
    "code" : "01068055000104",
    "display" : "PREFEITURA MUNICIPAL DE TAQUARAL DE GOIAS"
  },
  {
    "code" : "01304286000161",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE TRES RANCHOS"
  },
  {
    "code" : "01217538000115",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE TRINDADE"
  },
  {
    "code" : "15084338000146",
    "display" : "PREFEITURA MUNICIPAL DE CUIABA"
  },
  {
    "code" : "67360420000150",
    "display" : "PREFEITURA MUNICIPAL DE ALAMBARI"
  },
  {
    "code" : "84744994000140",
    "display" : "MUNICIPIO DE ALTO ALEGRE DOS PARECIS"
  },
  {
    "code" : "06191001000147",
    "display" : "PREFEITURA MUNICIPAL DE SANTA LUZIA"
  },
  {
    "code" : "08924029000171",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO RIO DO PEIXE"
  },
  {
    "code" : "13906789000196",
    "display" : "PREFEITURA MUNICIPAL DE BARRA DO CHOCA"
  },
  {
    "code" : "29247491000151",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CAMPOS DOS GOYTACAZES"
  },
  {
    "code" : "12335030000138",
    "display" : "PREFEITURA MUNICIPAL DE PAULO JACINTO"
  },
  {
    "code" : "12247268000101",
    "display" : "PREFEITURA MUNICIPAL DE PIACABUCU"
  },
  {
    "code" : "12200150000128",
    "display" : "PREFEITURA MUNICIPAL DE PILAR"
  },
  {
    "code" : "12335436000110",
    "display" : "PREFEITURA MUNICIPAL DE PINDOBA"
  },
  {
    "code" : "91553941000108",
    "display" : "PREFEITURA MUNICIPAL DE PIRAPO"
  },
  {
    "code" : "88861448000140",
    "display" : "PREFEITURA MUNICIPAL PIRATINI"
  },
  {
    "code" : "45749819000194",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA DO PASSA QUATRO"
  },
  {
    "code" : "44563591000180",
    "display" : "PREFEITURA MUNICIPAL DE BERNARDINO DE CAMPOS"
  },
  {
    "code" : "46179966000139",
    "display" : "PREFEITURA MUNICIPAL DE CRUZALIA"
  },
  {
    "code" : "15023922000191",
    "display" : "PREFEITURA MUNICIPAL DE CANARANA"
  },
  {
    "code" : "57264509000169",
    "display" : "PREFEITURA MUNICIPAL DE ESPIRITO SANTO DO TURVO"
  },
  {
    "code" : "03238581000192",
    "display" : "PREFEITURA MUNICIPAL DE NOVO SAO JOAQUIM"
  },
  {
    "code" : "03918869000108",
    "display" : "PREFEITURA MUNICIPAL DE SAO FELIX DO ARAGUAIA"
  },
  {
    "code" : "37464716000150",
    "display" : "PREFEITURA MUNICIPAL DE CONFRESA"
  },
  {
    "code" : "15024045000173",
    "display" : "PREFEITURA MUNICIPAL DE NOVA XAVANTINA"
  },
  {
    "code" : "15031669000118",
    "display" : "PREFEITURA MUNICIPAL DE SANTA TEREZINHA"
  },
  {
    "code" : "46643466000106",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DOS CAMPOS"
  },
  {
    "code" : "08999690000146",
    "display" : "VIGILANCIA SANITARIA DO MUNCIPIO DE SANTA CRUZ"
  },
  {
    "code" : "88572748000100",
    "display" : "PREFEITURA MUNICIPAL DE NOVA PETROPOLIS"
  },
  {
    "code" : "40893646000160",
    "display" : "PREFEITURA MUNICIPAL DE VERTENTE DO LERIO"
  },
  {
    "code" : "10164028000118",
    "display" : "MUNICIPIO DA ALIANCA"
  },
  {
    "code" : "11361862000166",
    "display" : "PREFEITURA MUNICIPAL DE SURUBIM"
  },
  {
    "code" : "03505013000100",
    "display" : "PREFEITURA MUNICIPAL DE BATAYPORA"
  },
  {
    "code" : "03217916000196",
    "display" : "PREFEITURA MUNICIPAL DE BELA VISTA"
  },
  {
    "code" : "01668777000191",
    "display" : "SMS DE SAO JOAO DO PIAUI"
  },
  {
    "code" : "56024581000156",
    "display" : "PREFEITURA MUNICIPAL DE RIBEIRAO PRETO"
  },
  {
    "code" : "07670821000184",
    "display" : "PREFEITURA MUNICIPAL DE OROS"
  },
  {
    "code" : "88702089000189",
    "display" : "PREFEITURA MUNICIPAL DE PANAMBI"
  },
  {
    "code" : "34847236000180",
    "display" : "CORPO DE BOMBEIROS MILITAR DO PARA"
  },
  {
    "code" : "07734148000107",
    "display" : "PREFEITURA MUNICIPAL DE PACUJA"
  },
  {
    "code" : "01803082000175",
    "display" : "PREFEITURA MUNICIPAL DE TIMON"
  },
  {
    "code" : "88860366000181",
    "display" : "PREFEITURA MUNICIPAL DE ARROIO GRANDE"
  },
  {
    "code" : "01614521000100",
    "display" : "MUNICIPIO DE NOVA UBIRATA"
  },
  {
    "code" : "05105127000199",
    "display" : "PREFEITURA MUNICIPAL DE ABAETETUBA"
  },
  {
    "code" : "11303906000100",
    "display" : "MUNICIPIO DE GARANHUNS"
  },
  {
    "code" : "09421426000193",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE IBAITI"
  },
  {
    "code" : "13922612000183",
    "display" : "MUNICIPIO DE BONINAL"
  },
  {
    "code" : "44518371000135",
    "display" : "PREFEITURA MUNICIPAL DE GARCA"
  },
  {
    "code" : "05832977000199",
    "display" : "MUNICIPIO DE SANTANA DO ARAGUAIA"
  },
  {
    "code" : "10113710000181",
    "display" : "PREFEITURA MUNICIPAL DE CABROBO"
  },
  {
    "code" : "14140701000130",
    "display" : "PREFEITURA MUNICIPAL DE UIBAI"
  },
  {
    "code" : "13234349000130",
    "display" : "MUNICIPIO DE BARRO ALTO"
  },
  {
    "code" : "18338848000190",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO ORIENTE"
  },
  {
    "code" : "04217362000190",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO LESTE"
  },
  {
    "code" : "24772162000106",
    "display" : "PREFEITURA MUNICIPAL DE NOVA MUTUM"
  },
  {
    "code" : "60625985000172",
    "display" : "LABORATORIO BIOCLINICO LTDA"
  },
  {
    "code" : "62070362000106",
    "display" : "COMPANHIA DO METROPOLITANO DE SAO PAULO METRO"
  },
  {
    "code" : "07963259000187",
    "display" : "PREFEITURA MUNICIPAL DE CANINDE"
  },
  {
    "code" : "01632094000184",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PICOS"
  },
  {
    "code" : "46634390000152",
    "display" : "PREFEITURA MUNICIPAL DE ITARARE"
  },
  {
    "code" : "04283578000153",
    "display" : "PREFEITURA MUNICIPAL DE NHAMUNDA"
  },
  {
    "code" : "83211375000128",
    "display" : "PREFEITURA MUNICIPAL DE ABEL FIGUEIREDO"
  },
  {
    "code" : "83267989000121",
    "display" : "PREFEITURA MNICIPAL DE AURRA DO PARA"
  },
  {
    "code" : "39223581000166",
    "display" : "PREFEITURA MUNICIPAL DE RIO DAS OSTRAS"
  },
  {
    "code" : "36488708000180",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SAO PEDRO DA ALDEIA"
  },
  {
    "code" : "28580694001093",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MENDES"
  },
  {
    "code" : "01623783000122",
    "display" : "MUNICIPIO DE SAO FRANCISCO DE ITABAPOANA"
  },
  {
    "code" : "45735479000142",
    "display" : "CASA BRANCA PREFEITURA"
  },
  {
    "code" : "46435921000188",
    "display" : "CENTRO DE SAUDE III DE DIVINOLANDIA"
  },
  {
    "code" : "36504470000130",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE PMVR"
  },
  {
    "code" : "44937365000112",
    "display" : "PREFEITURA MUNICIPAL DE MIRANTE DO PARANAPANEMA"
  },
  {
    "code" : "43162791000169",
    "display" : "PREFEITURA MUNICIPAL DE ALFREDO MARCONDES"
  },
  {
    "code" : "36350346000167",
    "display" : "PREFEITURA MUNICIPAL DE VILA PAVAO"
  },
  {
    "code" : "37420775000126",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS DO TOCANTINS"
  },
  {
    "code" : "13811484000109",
    "display" : "MUNICIPIO DE IGAPORA"
  },
  {
    "code" : "01791276000106",
    "display" : "MUNICIPIO DE PONTALINA"
  },
  {
    "code" : "18602011000107",
    "display" : "PREFEITURA DE PATOS DE MINAS"
  },
  {
    "code" : "76208867000107",
    "display" : "MUNICIPIO DE CASCAVEL"
  },
  {
    "code" : "06582464000130",
    "display" : "MUNICIPIO DE UMIRIM"
  },
  {
    "code" : "07411531000116",
    "display" : "MUNICIPIO DE ABAIARA"
  },
  {
    "code" : "23555170000138",
    "display" : "PREF M ACARAPE"
  },
  {
    "code" : "07568231000145",
    "display" : "PREF M AIUABA"
  },
  {
    "code" : "07598626000190",
    "display" : "PREF M ALCANTARAS"
  },
  {
    "code" : "07385503000171",
    "display" : "PREF M ALTANEIRA"
  },
  {
    "code" : "07594500000148",
    "display" : "PREF M ANTONINA DO NORTE"
  },
  {
    "code" : "01067305000183",
    "display" : "MUNICIPIO DE LEOPOLDO DE BULHOES"
  },
  {
    "code" : "18803072000132",
    "display" : "PREFEITURA MUNICIPAL DE BOCAIUVA"
  },
  {
    "code" : "86377553000183",
    "display" : "ORDEM AUXILIADORAS DA SENHORA EVANGELICA DE TIMBO"
  },
  {
    "code" : "14147490000168",
    "display" : "MUNICIPIO DE ITABUNA"
  },
  {
    "code" : "12264230000147",
    "display" : "LABORATORIO MUNICIPAL DE CORURIPE"
  },
  {
    "code" : "01803618000152",
    "display" : "PREFEITURA MUNICIPAL DE GURUPI"
  },
  {
    "code" : "07660350000123",
    "display" : "PREFEITURA MUNICIPAL DE CAMOCIM"
  },
  {
    "code" : "07598659000130",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DO ACARAU"
  },
  {
    "code" : "90832619000155",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO BOM"
  },
  {
    "code" : "91995365000159",
    "display" : "MUNICIPIO DE NOVA HARTZ"
  },
  {
    "code" : "10358182000120",
    "display" : "MUNICIPIO DE SANTA MARIA DA BOA VISTA"
  },
  {
    "code" : "07413255000125",
    "display" : "PREF MUNICIPAL DE JATI"
  },
  {
    "code" : "08785479000120",
    "display" : "MUNICIPIO DE GUARABIRA"
  },
  {
    "code" : "88141460000180",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DA BOA VISTA"
  },
  {
    "code" : "27142694000158",
    "display" : "PREFEITURA MUNICIPAL DE ANCHIETA"
  },
  {
    "code" : "06200745000180",
    "display" : "PREFEITURA MUNICIPAL DE PINHEIRO"
  },
  {
    "code" : "27174143000176",
    "display" : "PREFEITURA MUNICIPAL DE SAO GABRIEL DA PALHA"
  },
  {
    "code" : "07566045000177",
    "display" : "PREF M BELA CRUZ"
  },
  {
    "code" : "27142686000101",
    "display" : "UNIDADE BASICA DE SAUDE RITA BRUSCHI"
  },
  {
    "code" : "06021174000117",
    "display" : "PREFEITURA MUNICIPAL DE LAGO VERDE"
  },
  {
    "code" : "10091569000163",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CRUZ DO CAPIBARIBE PE"
  },
  {
    "code" : "06759104000160",
    "display" : "PREFEITURA MUNICIPAL DE MONTES ALTOS"
  },
  {
    "code" : "05760293000129",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "45699626000176",
    "display" : "PREFEITURA MUNICIPAL DE CAMPOS DO JORDAO"
  },
  {
    "code" : "45704053000121",
    "display" : "PREFEITURA MUNICIPAL DE CUNHA"
  },
  {
    "code" : "45167111000125",
    "display" : "PREFEITURA MUNICIPAL DE LAGOINHA"
  },
  {
    "code" : "46634291000170",
    "display" : "PREFEITURA MUNICIPAL DE ITAPETININGA"
  },
  {
    "code" : "76995448000154",
    "display" : "PREFEITURA MUNICIPAL DE PATO BRANCO"
  },
  {
    "code" : "08786626000187",
    "display" : "PREFEITURA MUNICIPAL PILOES"
  },
  {
    "code" : "03503612000195",
    "display" : "POLO ACADEMIA DA SAUDE DE GENERAL CARNEIRO"
  },
  {
    "code" : "08161614000167",
    "display" : "MUNICIPIO DE BREJINHO"
  },
  {
    "code" : "87613014000169",
    "display" : "MUNICIPIO DE BOSSOROCA"
  },
  {
    "code" : "14197628000133",
    "display" : "MUNICIPIO DE SAUDE"
  },
  {
    "code" : "07070873000110",
    "display" : "MUNICIPIO DE ESTREITO"
  },
  {
    "code" : "04214217000155",
    "display" : "MUNICIPIO DE JUNDIA"
  },
  {
    "code" : "11343910000193",
    "display" : "PREFEITURA MUNCIPAL DO RIBEIRAO"
  },
  {
    "code" : "01604139000107",
    "display" : "MUNICIPIO DE SEROPEDICA"
  },
  {
    "code" : "18307447000173",
    "display" : "MUNICIPIO DE PAULISTAS"
  },
  {
    "code" : "29131075000193",
    "display" : "MUNICIPIO DE MARICA"
  },
  {
    "code" : "76105535000199",
    "display" : "MUNICIPIO DE ARAUCARIA"
  },
  {
    "code" : "08993917000146",
    "display" : "MUNICIPIO DE CAMPINA GRANDE"
  },
  {
    "code" : "13927827000197",
    "display" : "MUNICIPIO DE SIMOES FILHO"
  },
  {
    "code" : "20059618000134",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DA REGIAO AMPLIADA OESTE P"
  },
  {
    "code" : "76161199000100",
    "display" : "MUNICIPIO DE CLEVELANDIA"
  },
  {
    "code" : "18125120000180",
    "display" : "PREFEITURA MUNICIPAL DE ARINOS"
  },
  {
    "code" : "04873592000107",
    "display" : "PREFEITURA MUNICIPAL DE BRAGANCA"
  },
  {
    "code" : "46248837000155",
    "display" : "MUNICIPIO DE VARGEM GRANDE DO SUL"
  },
  {
    "code" : "01067479000146",
    "display" : "PREFEITURA MUNICIPAL DE ANAPOLIS SMS"
  },
  {
    "code" : "05943030000155",
    "display" : "MUNICIPIO DE BOA VISTA"
  },
  {
    "code" : "07810468000190",
    "display" : "CAF"
  },
  {
    "code" : "59754648000104",
    "display" : "MUNICIPIO DE ILHA SOLTEIRA"
  },
  {
    "code" : "06052138000110",
    "display" : "PREITURA MUNICIPAL DE BURITI BRAVO"
  },
  {
    "code" : "37464997000140",
    "display" : "PREFEITURA MUNICIPAL DE TABAPORA"
  },
  {
    "code" : "18291385000159",
    "display" : "PREFEITURA MUNICIPAL DE NOVA SERRANA"
  },
  {
    "code" : "95778056000188",
    "display" : "PREFEITURA DE COCAL DO SUL"
  },
  {
    "code" : "01825779000147",
    "display" : "MUNICIPIO DE NAZARE DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "07605850000162",
    "display" : "MUNICIPIO DE MARACANAU"
  },
  {
    "code" : "04477600000104",
    "display" : "MUNICIPIO DE NOVA OLINDA DO NORTE"
  },
  {
    "code" : "76208859000152",
    "display" : "MUNICIPIO DE NOVA AURORA"
  },
  {
    "code" : "01298330000178",
    "display" : "PREFEITURA MUNICIPAL DE ABADIANIA"
  },
  {
    "code" : "13798152000123",
    "display" : "PREFEITURA MUNICIPAL DE IBOTIRAMA"
  },
  {
    "code" : "02056729000105",
    "display" : "MUNICIPIO DE RIO VERDE"
  },
  {
    "code" : "01864999000180",
    "display" : "MUNICIPIO DE BARRO DURO SECRETARIA MUNICIPAL DE SAUDE DE BA"
  },
  {
    "code" : "88541354000194",
    "display" : "FARMACIA MUNICIPAL"
  },
  {
    "code" : "06214258000177",
    "display" : "PREFEITURA MUNICIPAL DE SAO BENTO MA"
  },
  {
    "code" : "77774867000129",
    "display" : "MUNICIPIO DE MANGUEIRINHA"
  },
  {
    "code" : "44959021000104",
    "display" : "MUNICIPIO DE GUARUJA"
  },
  {
    "code" : "10150050000109",
    "display" : "MUNICIPIO DE ITAMBE"
  },
  {
    "code" : "16429268000183",
    "display" : "MUNICIPIO DE SAO JOSE DA VITORIA"
  },
  {
    "code" : "07391006000186",
    "display" : "CENTRO DE ESPECIALIDADES ODONTOLOGICAS ANTONIO PIRES TAVARES"
  },
  {
    "code" : "24651200000172",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "05138730000177",
    "display" : "MUNICIPIO DE ITAITUBA"
  },
  {
    "code" : "82911249000113",
    "display" : "MUNICIPIO DE ARARANGUA"
  },
  {
    "code" : "16829640000149",
    "display" : "MUNICIPIO DE ARAGUARI"
  },
  {
    "code" : "29138377000193",
    "display" : "POSTO DE SAUDE VALE DA CACHOEIRA"
  },
  {
    "code" : "01612345000169",
    "display" : "MUNICIPIO DE BERNARDO DO MEARIM"
  },
  {
    "code" : "13672605000170",
    "display" : "MUNICIPIO DE UNA"
  },
  {
    "code" : "82538851000157",
    "display" : "MUNICIPIO DE IMARUI"
  },
  {
    "code" : "32147670000806",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SAQUAREMA"
  },
  {
    "code" : "18017376000174",
    "display" : "PREFEITURA MUNICIPAL DE MIRABELA"
  },
  {
    "code" : "05830872000109",
    "display" : "PREFEITURA MUNICIPAL DE LABREA"
  },
  {
    "code" : "04628681000198",
    "display" : "MUNICIPIO DE PRESIDENTE FIGUEIREDO"
  },
  {
    "code" : "06903553000130",
    "display" : "PREFEITURA MUNICIPAL DE CARUTAPERA"
  },
  {
    "code" : "23066814000124",
    "display" : "MUNICIPIO DE FERREIRA GOMES"
  },
  {
    "code" : "03238920000130",
    "display" : "PREFEITURA MUNICIPAL DE NOVA OLIMPIA"
  },
  {
    "code" : "15023971000124",
    "display" : "PREFEITURA MUNICIPAL DE PARANATINGA"
  },
  {
    "code" : "04888830000158",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CRUZ DO ARARI"
  },
  {
    "code" : "01634074000142",
    "display" : "PREFEITURA MUNICIPAL DE AGUIARNOPOLIS"
  },
  {
    "code" : "17695008000112",
    "display" : "MUNICIPIO DE TRES MARIAS"
  },
  {
    "code" : "18278069000147",
    "display" : "PREFEITURA MUNICIPAL DE VAZANTE"
  },
  {
    "code" : "13891528000140",
    "display" : "PREFEITURA MUNICIPAL DE LAPAO"
  },
  {
    "code" : "18668624000147",
    "display" : "PREFEITURA MUNICIPAL DE MUZAMBINHO"
  },
  {
    "code" : "07551179000114",
    "display" : "MUNICIPIO DE QUITERIANOPOLIS"
  },
  {
    "code" : "13743281000114",
    "display" : "MUNICIPIO DE SALINAS DA MARGAGRIDA"
  },
  {
    "code" : "28916716000152",
    "display" : "UNIDADE AMBULATORIAL PEDIATRICA"
  },
  {
    "code" : "76970383000192",
    "display" : "ACADEMIA DA SAUDE DE JARDIM OLINDA"
  },
  {
    "code" : "08740466000135",
    "display" : "MUNICIPIO DE PEDRA LAVRADA"
  },
  {
    "code" : "06209936000103",
    "display" : "PREFEITURA MUNICIPAL DE PALMEIRANDIA"
  },
  {
    "code" : "83102343000194",
    "display" : "MUNICIPIO DE BRUSQUE"
  },
  {
    "code" : "29076130000190",
    "display" : "MUNICIPIO DE VALENCA"
  },
  {
    "code" : "45227337000174",
    "display" : "AMBULANCIA SAMU 01"
  },
  {
    "code" : "02458170000140",
    "display" : "SMS DE BERTOLINIA"
  },
  {
    "code" : "10359560000190",
    "display" : "MUNICIPIO DE IGARASSU"
  },
  {
    "code" : "07209225000100",
    "display" : "PREFEITURA MUNICIPAL DE ITANHANGA"
  },
  {
    "code" : "01598547000101",
    "display" : "FARMACIA BASICA MUNICIPAL DE RIBAMAR FIQUENE"
  },
  {
    "code" : "04461836000144",
    "display" : "MANAUS SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "34887935000153",
    "display" : "PREFEITURA MUNICIPAL DE VITORIA DO XINGU"
  },
  {
    "code" : "08921876000182",
    "display" : "MUNICIPIO DE RIACHO DOS CAVALOS"
  },
  {
    "code" : "18677591000100",
    "display" : "MUNICIPIO DE EXTREMA"
  },
  {
    "code" : "05193115000163",
    "display" : "MUNICIPIO DE SAO DOMINGOS DO CAPIM"
  },
  {
    "code" : "05733472000177",
    "display" : "PREFEITURA MUNICIPAL DE CURURUPU MA"
  },
  {
    "code" : "13809397000109",
    "display" : "PREFEITURA MUNICIPAL DE RIBEIRA DO POMBAL"
  },
  {
    "code" : "82892373000189",
    "display" : "PREFEITURA MUNICIPAL DE GOVERNADOR CELSO RAMOS"
  },
  {
    "code" : "47970769000104",
    "display" : "PREFEITURA MUNICIPAL DE FRANCA"
  },
  {
    "code" : "44544880000132",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "05149091000145",
    "display" : "PREFEITURA MUNICIPAL DE CAPANEMA"
  },
  {
    "code" : "01612545000111",
    "display" : "MUNICIPIO DE BELAGUA"
  },
  {
    "code" : "23098510000149",
    "display" : "PREFEITURA MUNICIPAL DE ARAPORA"
  },
  {
    "code" : "01787506000155",
    "display" : "MUNICIPIO DE CALDAS NOVAS"
  },
  {
    "code" : "83755850000127",
    "display" : "PREFEITURA MUNICIPAL DE PONTE ALTA"
  },
  {
    "code" : "17095043000109",
    "display" : "MUNICIPIO DE BARBACENA"
  },
  {
    "code" : "27142058000126",
    "display" : "MUNICIPIO DE VITORIA"
  },
  {
    "code" : "17695024000105",
    "display" : "PREFEITURA MUNICIPAL DE CURVELO"
  },
  {
    "code" : "11251832000105",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "33781055000135",
    "display" : "FIOCRUZ ICC LAB LEISHMANIOSE"
  },
  {
    "code" : "23455313000130",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "27142702000166",
    "display" : "CENTRAL DE ABASTECIMENTO FARMACEUTICA"
  },
  {
    "code" : "45176005000108",
    "display" : "MUNICIPIO DE TAUBATE"
  },
  {
    "code" : "58200015000183",
    "display" : "MUNICIPIO DE SANTOS"
  },
  {
    "code" : "18299453000126",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE SANTA M DE ITABIRA"
  },
  {
    "code" : "01612689000178",
    "display" : "MUNICIPIO DE MATUREIA"
  },
  {
    "code" : "06125389000188",
    "display" : "PREFEITURA MUNICIPAL DE SAO BERNARDO"
  },
  {
    "code" : "18385138000111",
    "display" : "PREFEITURA MUNICIPAL DE CAPUTIRA"
  },
  {
    "code" : "01612981000190",
    "display" : "CLINICA DE OFTALMOLOGIA"
  },
  {
    "code" : "00394494014439",
    "display" : "MINISTERIO DA JUSTICA E SEGURANCA PUBLICA"
  },
  {
    "code" : "33255043000177",
    "display" : "PREFEITURA MUNCIPAL DE COMBINADO"
  },
  {
    "code" : "23489834000108",
    "display" : "POSTO DE SAUDE DE LAURA"
  },
  {
    "code" : "13702238000100",
    "display" : "MUNICIPIO DE BARRA DO MENDES"
  },
  {
    "code" : "68319748000195",
    "display" : "MUNICIPIO DE GUATAPARA"
  },
  {
    "code" : "18301036000170",
    "display" : "PREFEITURA MUNICIPAL DE LUZ"
  },
  {
    "code" : "46341038000129",
    "display" : "PREFEITURA DO MUNICIPIO DE PIRACICABA"
  },
  {
    "code" : "01180645000116",
    "display" : "PREFEITURA MUNICIPAL CRISTIANOPOLIS"
  },
  {
    "code" : "88117718000103",
    "display" : "PREFEITURA MUNICIPAL DE BUTIA"
  },
  {
    "code" : "46522942000130",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANDRE"
  },
  {
    "code" : "03343118000100",
    "display" : "PREFEITURA MUNICIPAL DE PARANAIBA"
  },
  {
    "code" : "36475879000175",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CABO FRIO"
  },
  {
    "code" : "08888968000108",
    "display" : "PREFEITURA MUNICIPAL DE PRINCESA ISABEL"
  },
  {
    "code" : "10408839000117",
    "display" : "PREFEITURA DA CIDADE DO PAULISTA"
  },
  {
    "code" : "18140764000148",
    "display" : "PREFEITURA MUNICIPAL DE SACRAMENTO"
  },
  {
    "code" : "04530135000110",
    "display" : "UNIDADE DE ATENCAO A SAUDE INDIGENA"
  },
  {
    "code" : "00965152000129",
    "display" : "PREFEITURA MUNICIPAL DE CAMPINAPOLIS"
  },
  {
    "code" : "03788239000166",
    "display" : "PREFEITURA MUNICIPAL DE TANGARA DA SERRA"
  },
  {
    "code" : "76175918000133",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "04204945000186",
    "display" : "PREFEITURA MUNICIPAL DE SERRA NOVA DOURADA"
  },
  {
    "code" : "11049806000190",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "00394544004504",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA XINGU"
  },
  {
    "code" : "18017368000128",
    "display" : "MUNICIPIO DE JURAMENTO"
  },
  {
    "code" : "17947581000176",
    "display" : "PREFEITURA MUNICIPAL DE MURIAE"
  },
  {
    "code" : "27165729000174",
    "display" : "PREFEITURA MUNICIPAL DE COLATINA"
  },
  {
    "code" : "95440517000108",
    "display" : "MUNICIPIO DE SANTA CRUZ DO SUL"
  },
  {
    "code" : "37464948000108",
    "display" : "PREFEITURA MUNICIPAL DE SAO PEDRO DA CIPA"
  },
  {
    "code" : "01612649000126",
    "display" : "PREFEITURA MUNICIPAL DE TENORIO"
  },
  {
    "code" : "12842829000110",
    "display" : "PREFEITURA MUNICIPAL DE TEOTONIO VILELA"
  },
  {
    "code" : "45780095000141",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO LIMPO PAULISTA"
  },
  {
    "code" : "47563325000146",
    "display" : "AMBULATORIO DE ESPECIALIDADES DE PIQUETE"
  },
  {
    "code" : "18468058000120",
    "display" : "MUNICIPIO DE SERRA DO SALITRE"
  },
  {
    "code" : "25061722000187",
    "display" : "MUNICIPIO DE BURITI DO TOCANTINS"
  },
  {
    "code" : "23804149000129",
    "display" : "PREFEITURA MUNICIPAL DE PONTE NOVA"
  },
  {
    "code" : "05854633000180",
    "display" : "MUNICIPIO DE JACUNDA"
  },
  {
    "code" : "34887950000100",
    "display" : "MUNICIPIO DE BRASIL NOVO"
  },
  {
    "code" : "84263862000105",
    "display" : "PREFEIRURA MUNICIPAL DE NOVA ESPERANCA DO PIRIA"
  },
  {
    "code" : "04218960000183",
    "display" : "MUNICIPIO DE ARROIO DO PADRE"
  },
  {
    "code" : "35667377000183",
    "display" : "MUNICIPIO DE DORMENTES"
  },
  {
    "code" : "13927819000140",
    "display" : "MUNICIPIO DE LAURO DE FREITAS"
  },
  {
    "code" : "08079402000135",
    "display" : "PREFEITURA MUNICIPAL DE SAO GONCALO DO AMARANTE"
  },
  {
    "code" : "03330461000110",
    "display" : "UNIDADE BASICA DE SAUDE CENTRO"
  },
  {
    "code" : "01065846000172",
    "display" : "MUNICIPIO DE GOIANESIA"
  },
  {
    "code" : "77816510000166",
    "display" : "MUNICIPIO DE FRANCISCO BELTRAO"
  },
  {
    "code" : "83009910000162",
    "display" : "MUNICIPIO DE FAXINAL DOS GUEDES"
  },
  {
    "code" : "10282945000105",
    "display" : "MUNICIPIO DE SERRA TALHADA"
  },
  {
    "code" : "07488679000159",
    "display" : "PREFEITURA MUNICIPAL DE PALHANO"
  },
  {
    "code" : "12207403000195",
    "display" : "PREFEITURA MUNICIPAL DE LIMOEIRO DE ANADIA"
  },
  {
    "code" : "01612338000167",
    "display" : "PREFEITURA MUNICIPAL DE SUCUPIRA DO RIACHAO"
  },
  {
    "code" : "00699197000107",
    "display" : "PREFEITURA MUNICIPAL DE NOVA UNIAO"
  },
  {
    "code" : "00394544010300",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "05277173000175",
    "display" : "PREFEITURA MUNICIPAL DE PASTOS BONS"
  },
  {
    "code" : "25005166000121",
    "display" : "MUNICIPIO DE MONTIVIDIU DO NORTE"
  },
  {
    "code" : "00394544004768",
    "display" : "PREFEITURA MUNICIPAL DE NIOAQUE"
  },
  {
    "code" : "01615422000134",
    "display" : "MUNICIPIO DE CUPARAQUE"
  },
  {
    "code" : "01801612000146",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "46179941000135",
    "display" : "MUNICIPIO DE ASSIS"
  },
  {
    "code" : "13825476000103",
    "display" : "MUNICIPIO DE SANTO ANTONIO DE JESUS"
  },
  {
    "code" : "19718402000154",
    "display" : "PREFEITURA MUNICIPAL DE CRISTIANO OTONI"
  },
  {
    "code" : "46680500000112",
    "display" : "MUNICIPIO DE GUARATINGUETA"
  },
  {
    "code" : "13104427000181",
    "display" : "MUNICIPIO DE RIBEIROPOLIS"
  },
  {
    "code" : "10091502000129",
    "display" : "PREFEITURA MUNICIPAL DE ALTINHO"
  },
  {
    "code" : "22078679000174",
    "display" : "UNIVERSIDADE FEDERAL DE LAVRAS"
  },
  {
    "code" : "44880060000111",
    "display" : "PREFEITURA MUNICIPAL DE DRACENA"
  },
  {
    "code" : "46578514000120",
    "display" : "MUNICIPIO DE PERUIBE"
  },
  {
    "code" : "51816247000111",
    "display" : "MUNICIPIO DE MONTE ALTO"
  },
  {
    "code" : "76205970000195",
    "display" : "PREFEITURA MUNICIPAL DE LARANJEIRAS DO SUL"
  },
  {
    "code" : "45332095000189",
    "display" : "AMBULATORIO DE SINDROMES GRIPAIS COVID 19"
  },
  {
    "code" : "40245920000194",
    "display" : "SECRETARIA DE ESTADO DA JUSTICA FAMILIA E TRABALHO SEJUF"
  },
  {
    "code" : "05125992000105",
    "display" : "PREFEITURA MUNICIPAL DE SAO FRANCISCO DO PARA"
  },
  {
    "code" : "04092714000128",
    "display" : "PREFEITURA MUNICIPAL DE CACOAL"
  },
  {
    "code" : "01597627000134",
    "display" : "PREFEITURA MUNICIPAL DE GOVERNADOR EDISON LOBAO"
  },
  {
    "code" : "11256054000139",
    "display" : "MUNICIPIO DE TORITAMA"
  },
  {
    "code" : "10143246000176",
    "display" : "MUNICIPIO DE LAJEDO"
  },
  {
    "code" : "79372553000125",
    "display" : "MUNICIPIO DE JOSE BOITEUX"
  },
  {
    "code" : "90873787000199",
    "display" : "MUNICIPIO DE BOM PRINCIPIO"
  },
  {
    "code" : "24772147000168",
    "display" : "UNIDADE DE SAUDE DA FAMILIA NOVA JANGADA"
  },
  {
    "code" : "08358889000195",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CRUZ"
  },
  {
    "code" : "50122571000177",
    "display" : "MUNICIPIO DE ITATIBA"
  },
  {
    "code" : "10122661000143",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAQUIM DO MONTE"
  },
  {
    "code" : "26218636000106",
    "display" : "PREFEITURA MUNICIPAL DE CATUJI"
  },
  {
    "code" : "16899700000108",
    "display" : "PREFEITURA MUNICIPAL DE IBIAI"
  },
  {
    "code" : "77008068000141",
    "display" : "MUNICIPIO DE IBAITI"
  },
  {
    "code" : "76105675000167",
    "display" : "MUNICIPIO DE PIRAQUARA"
  },
  {
    "code" : "37212719000104",
    "display" : "MUNICIPIO DE NOVA ALVORADA DO SUL"
  },
  {
    "code" : "09680315000100",
    "display" : "PREFEITURA MUNICIPAL DA ILHA DE ITAMARACA"
  },
  {
    "code" : "10265429000164",
    "display" : "MUNICIPIO DE POCAO"
  },
  {
    "code" : "83102418000137",
    "display" : "MUNICIPIO DE IBIRAMA"
  },
  {
    "code" : "06018568000116",
    "display" : "CENTRO ESPECIALIZADO DE ATENCAO A SAUDE DA MULHER"
  },
  {
    "code" : "01613315000177",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DO MATO"
  },
  {
    "code" : "12553806000196",
    "display" : "MUNICIPIO DE MIRANDA DO NORTE"
  },
  {
    "code" : "14131569000109",
    "display" : "MUNICIPIO DE IBIRATAIA"
  },
  {
    "code" : "18404772000154",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01761198000199",
    "display" : "SMS E SANEAMENTO DE LUZILANDIA"
  },
  {
    "code" : "08737694000156",
    "display" : "PREFEITURA MUNICIPAL DE FAGUNDES"
  },
  {
    "code" : "00394544002986",
    "display" : "DSEI VALE DO JAVARI"
  },
  {
    "code" : "08942211000155",
    "display" : "MUNICIPIO DE SANTANA DOS GARROTES"
  },
  {
    "code" : "87613493000113",
    "display" : "PREFEITURA MUNICIPAL DE TAPERA"
  },
  {
    "code" : "18260505000150",
    "display" : "PREFEITURA MUNICIPAL DE PRATA"
  },
  {
    "code" : "39217831000155",
    "display" : "MUNICIPIO DE VARRE SAI"
  },
  {
    "code" : "18505347000151",
    "display" : "FARMACIA DE MINAS"
  },
  {
    "code" : "01612470000179",
    "display" : "MUNICIPIO DE ALCANTIL"
  },
  {
    "code" : "29115474000160",
    "display" : "MUNICIPIO DE MACAE"
  },
  {
    "code" : "13650403000128",
    "display" : "PREFEITURA MUNICIPAL DE TEIXEIRA DE FREITAS"
  },
  {
    "code" : "08349078000128",
    "display" : "PREFEITURA MUNICIPAL DE PATU"
  },
  {
    "code" : "25324187000100",
    "display" : "PREFEITURA MUNICIPAL DE TURMALINA"
  },
  {
    "code" : "76017458000115",
    "display" : "MUNICIPIO DE PARANAGUA"
  },
  {
    "code" : "87849923000109",
    "display" : "MUNICIPIO DE BENTO GONCALVES"
  },
  {
    "code" : "46523031000128",
    "display" : "SAMU SERVICO DE ATENDIMENTO DE EMERGENCIA"
  },
  {
    "code" : "37344413000101",
    "display" : "PREFEITURA MUNICIPAL DE JAU DO TOCANTINS"
  },
  {
    "code" : "44438968000170",
    "display" : "PREFEITURA MUNICIPAL DE MIRANDOPOLIS"
  },
  {
    "code" : "47018676000176",
    "display" : "REDE MUNICIPAL DR MARIO GATTI DE URGENCIA EMERGENCIA E HOS"
  },
  {
    "code" : "75132860000188",
    "display" : "MUNICIPIO DE ALVORADA DO SUL"
  },
  {
    "code" : "18116129000125",
    "display" : "PREFEITURA MUNICIPAL DE BALDIM"
  },
  {
    "code" : "07673106000103",
    "display" : "PREFEITURA MUNICIPAL DE FORQUILHA"
  },
  {
    "code" : "27165554000367",
    "display" : "PREFEITURA MUNICIPAL DE VILA VELHA"
  },
  {
    "code" : "77721363000140",
    "display" : "MUNICIPIO DE ORTIGUEIRA"
  },
  {
    "code" : "46523023000181",
    "display" : "CARRETA DA SAUDE CONSULTA EM DIA"
  },
  {
    "code" : "18244400000108",
    "display" : "PREFEITURA MUNICIPAL DE IJACI"
  },
  {
    "code" : "83102459000123",
    "display" : "PREFEITURA MUNICIPAL DE JARAGUA DO SUL"
  },
  {
    "code" : "46223723000150",
    "display" : "PREFEITURA MUNICIPAL DE TAGUAI"
  },
  {
    "code" : "46940888000143",
    "display" : "PREFEITURA MUNICIPAL DE DUMONT"
  },
  {
    "code" : "04876389000194",
    "display" : "MUNICIPIO DE BREVES"
  },
  {
    "code" : "13761713000110",
    "display" : "MUNICIPIO DE PRADO"
  },
  {
    "code" : "27165638000139",
    "display" : "MUNICIPIO DE CASTELO"
  },
  {
    "code" : "01612155000141",
    "display" : "PREFEITURA MUNICIPAL DE SOORETAMA"
  },
  {
    "code" : "24518573000170",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "45755238000165",
    "display" : "CLINICA DE SAUDE EM ACAO UBS IRMA LUIZINHA MERCANTE"
  },
  {
    "code" : "07520224000173",
    "display" : "MUNICIPIO DE BAIXIO"
  },
  {
    "code" : "08087561000181",
    "display" : "PREFEITURA MUNICIPAL DE PARELHAS"
  },
  {
    "code" : "27174168000170",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "23718034000111",
    "display" : "PREF M JIJOCA DE JERICOACOARA"
  },
  {
    "code" : "44927267000102",
    "display" : "PREFEITURA MUNICIPAL DE PACAEMBU"
  },
  {
    "code" : "88084942000146",
    "display" : "MUNICIPIO DE PINHEIRO MACHADO"
  },
  {
    "code" : "35561471000153",
    "display" : "MUNICIPIO DE PARIPUEIRA"
  },
  {
    "code" : "13797600000174",
    "display" : "MUNICIPIO DE BROTAS DE MACAUBAS"
  },
  {
    "code" : "34823518000147",
    "display" : "PREFEITURA MUNICIPAL DE TERRA ALTA"
  },
  {
    "code" : "83021808000182",
    "display" : "MUNICIPIO DE CHAPECO"
  },
  {
    "code" : "07587983000153",
    "display" : "PREFEITURA MUNICIPAL ASSARE"
  },
  {
    "code" : "07663917000115",
    "display" : "MUNICIPIO DE CRUZ"
  },
  {
    "code" : "45742707000101",
    "display" : "MUNICIPIO DE TAPIRATIBA"
  },
  {
    "code" : "01622882000190",
    "display" : "MUNICIPIO DE TIBAU"
  },
  {
    "code" : "46523171000104",
    "display" : "MUNICIPIO DE OSASCO"
  },
  {
    "code" : "45192275000102",
    "display" : "PREFEITURA MUNICIPAL DE CACHOEIRA PAULISTA"
  },
  {
    "code" : "11049855000123",
    "display" : "FUNDO MUNICIPAL DE SAUDE DA VITORIA DE SANTO ANTAO"
  },
  {
    "code" : "36492221000171",
    "display" : "HOSPITAL MUNICIPAL DRA JAQUELINE PRATES"
  },
  {
    "code" : "45663556000104",
    "display" : "MUNICIPIO DE CASTILHO"
  },
  {
    "code" : "22679153000140",
    "display" : "PREFEITURA MUNICIPAL DE SAO FRANCISCO"
  },
  {
    "code" : "81531162000158",
    "display" : "MUNICIPIO DE FORQUILHINHA"
  },
  {
    "code" : "94706033000103",
    "display" : "SAUDE NA NATUREZA"
  },
  {
    "code" : "13846902000195",
    "display" : "MUNICIPIO DE ITACARE"
  },
  {
    "code" : "11495910000109",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PIRES FERREIRA"
  },
  {
    "code" : "13825500000104",
    "display" : "PREFEITURA SAO MIGUEL DAS MATAS"
  },
  {
    "code" : "17754144000136",
    "display" : "PREFEITURA MUNICIPAL DE GOUVEIA"
  },
  {
    "code" : "82821208000136",
    "display" : "MUNICIPIO DE ITAPIRANGA"
  },
  {
    "code" : "02687908000140",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "45339363000194",
    "display" : "MUNICIPIO DE PORTO FERREIRA"
  },
  {
    "code" : "07778129000174",
    "display" : "MUNICIPIO DE SAO BENEDITO"
  },
  {
    "code" : "76021450000122",
    "display" : "MUNICIPIO DE SAO MATEUS DO SUL"
  },
  {
    "code" : "08948697000562",
    "display" : "PREFEITURA MUNICIPAL DE POMBAL"
  },
  {
    "code" : "05149182000180",
    "display" : "MUNICIPIO DE SANTAREM NOVO"
  },
  {
    "code" : "37344355000108",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SANDOLANDIA"
  },
  {
    "code" : "75788349000139",
    "display" : "MUNICIPIO DE JAPURA"
  },
  {
    "code" : "75381178000129",
    "display" : "MUNICIPIO DE SAO TOME"
  },
  {
    "code" : "10346096000106",
    "display" : "PREFEITURA MUNICIPAL DE AFOGADOS DA INGAZEIRA"
  },
  {
    "code" : "01067107000110",
    "display" : "MUNICIPIO DE AURORA DO TOCANTINS"
  },
  {
    "code" : "02865724000123",
    "display" : "MUNICIPIO DE CARACOL SECRETARIA DE SAUDE"
  },
  {
    "code" : "18008904000129",
    "display" : "MUNICIPIO DE CRUZILIA"
  },
  {
    "code" : "46137451000176",
    "display" : "MUNICIPIO DE PIRATININGA"
  },
  {
    "code" : "13648241000193",
    "display" : "MUNICIPIO DE PEDRAO"
  },
  {
    "code" : "02701953000102",
    "display" : "MUNICIPIO DE BENEDITINOS SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "05193123000100",
    "display" : "MUNICIPIO DE IRITUIA"
  },
  {
    "code" : "08993925000192",
    "display" : "MUNICIPIO DE BARRA DE SANTA ROSA"
  },
  {
    "code" : "66229717000118",
    "display" : "PREFEITURA MUNICIPAL DE UBAPORANGA"
  },
  {
    "code" : "05263116000137",
    "display" : "MUNICIPIO DE ALTAMIRA"
  },
  {
    "code" : "01612351000116",
    "display" : "MUNICIPIO DE MARCACAO"
  },
  {
    "code" : "04888517000110",
    "display" : "MUNICIPIO DE SALVATERRA"
  },
  {
    "code" : "04426383000115",
    "display" : "PREFEITURA MUNICIPAL DE TEFE"
  },
  {
    "code" : "01612771000100",
    "display" : "MUNICIPIO DE SERTAOZINHO"
  },
  {
    "code" : "12250916000189",
    "display" : "MUNICIPIO DE SANTANA DO IPANEMA"
  },
  {
    "code" : "06101117000148",
    "display" : "MUNICIPIO DE GOVERNADOR EUGENIO BARROS"
  },
  {
    "code" : "13232996000102",
    "display" : "MUNICIPIO DE FILADELFIA"
  },
  {
    "code" : "46151718000180",
    "display" : "PREFEITURA MUNICIPAL DE BIRIGUI"
  },
  {
    "code" : "24850109000186",
    "display" : "MUNICIPIO DE ITAGUARI"
  },
  {
    "code" : "65711954000158",
    "display" : "CLINICA ESPECIALIZADA DE SAUDE DE NOVA CANAA PAULISTA"
  },
  {
    "code" : "03155934000190",
    "display" : "PREFEITURA MUNICIPAL DE NAVIRAI"
  },
  {
    "code" : "06240352000109",
    "display" : "MUNICIPIO DE PRIMEIRA CRUZ"
  },
  {
    "code" : "00749590000150",
    "display" : "SMS DE BOM JESUS"
  },
  {
    "code" : "07533946000162",
    "display" : "MUNICIPIO DE TRAIRI"
  },
  {
    "code" : "01612687000189",
    "display" : "PREFEITURA MUNICIPAL DE CAJAZEIRINHAS"
  },
  {
    "code" : "06137293000130",
    "display" : "PREFEITURA MUNICIPAL DE DOM PEDRO"
  },
  {
    "code" : "84306620000143",
    "display" : "PREFEITURA MUNICIPAL DE BUJARI"
  },
  {
    "code" : "77001311000108",
    "display" : "MUNICIPIO DE CASTRO"
  },
  {
    "code" : "13915632000127",
    "display" : "PREFEITURA MUNICIPAL DE JUAZEIRO"
  },
  {
    "code" : "07777800000162",
    "display" : "UNIVERSIDADE FEDERAL DO RECONCAVO DA BAHIA UFRB"
  },
  {
    "code" : "13743760000130",
    "display" : "MUNICIPIO DE ITAMBE"
  },
  {
    "code" : "13394044000195",
    "display" : "PREFEITURA MUNICIPAL DE DIAS DAVILA"
  },
  {
    "code" : "05893631000109",
    "display" : "MUNICIPIO DE GUAJARA MIRIM"
  },
  {
    "code" : "46137477000114",
    "display" : "CAPS I IACANGA"
  },
  {
    "code" : "45318185000115",
    "display" : "PREFEITURA MUNICIPAL DE PATROCINIO PAULISTA"
  },
  {
    "code" : "02296325000199",
    "display" : "PREFEITURA MUNICIPAL DE BRITANIA"
  },
  {
    "code" : "08311904000140",
    "display" : "PREFEITURA MUNICIPAL DE POCO BRANCO"
  },
  {
    "code" : "04104816000116",
    "display" : "PREFEITURA MUNICIPAL DE ARIQUEMES"
  },
  {
    "code" : "46634044000174",
    "display" : "PREFEITURA MUNICIPAL DE SOROCABA"
  },
  {
    "code" : "04628418000107",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO DO UATUMA"
  },
  {
    "code" : "24772287000136",
    "display" : "MUNICIPIO DE CAMPO NOVO DO PARECIS"
  },
  {
    "code" : "06138911000166",
    "display" : "MUNICIPIO DE TUNTUM"
  },
  {
    "code" : "13908702000110",
    "display" : "MUNICIPIO DE CAMPO FORMOSO"
  },
  {
    "code" : "18239590000175",
    "display" : "MUNICIPIO DE BOA ESPERANCA"
  },
  {
    "code" : "13796073000183",
    "display" : "MUNICIPIO DE ARATUIPE"
  },
  {
    "code" : "12122065000199",
    "display" : "PREFEITURA MUNICIPAL DE ZE DOCA"
  },
  {
    "code" : "02056711000103",
    "display" : "MUNICIPIO DE SANTA HELENA DE GOIAS"
  },
  {
    "code" : "07811946000187",
    "display" : "PREF M SABOEIRO"
  },
  {
    "code" : "08349003000147",
    "display" : "MUNICIPIO DE JANDUIS"
  },
  {
    "code" : "46603395000118",
    "display" : "MUNICIPIO DE SAO FRANCISCO"
  },
  {
    "code" : "45148970000177",
    "display" : "PREFEITURA MUNICIPAL DE ORINDIUVA"
  },
  {
    "code" : "11361904000169",
    "display" : "MUNICIPIO DE TIMBAUBA"
  },
  {
    "code" : "08355471000124",
    "display" : "PREFEITURA MUNICIPAL DE CORONEL JOAO PESSOA"
  },
  {
    "code" : "06089163000179",
    "display" : "MUNICIPIO DE SAO FRANCISCO DO MARANHAO"
  },
  {
    "code" : "11358157000100",
    "display" : "PREFEITURA MUNICIPAL DE ITAPETIM"
  },
  {
    "code" : "33266248000158",
    "display" : "MUNICIPIO DE NOVO ALEGRE"
  },
  {
    "code" : "82843582000132",
    "display" : "FARMACIA PUBLICA MUNICIPAL DE URUBICI"
  },
  {
    "code" : "16440778000151",
    "display" : "MUNICIPIO DE MUQUEM DO SAO FRANCISCO"
  },
  {
    "code" : "06553937000170",
    "display" : "PM DE OEIRAS"
  },
  {
    "code" : "00783827000119",
    "display" : "SMS DE UNIAO"
  },
  {
    "code" : "29138328000150",
    "display" : "MUNICIPIO DE DUQUE DE CAXIAS"
  },
  {
    "code" : "06376974000150",
    "display" : "PREFEITURA MUNICIPAL DE JOSELANDIA"
  },
  {
    "code" : "10260222000105",
    "display" : "MUNICIPIO DE BELO JARDIM"
  },
  {
    "code" : "10122307000119",
    "display" : "MUNICIPIO DE SAIRE"
  },
  {
    "code" : "06351514000178",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DE RIBAMAR"
  },
  {
    "code" : "06140594000112",
    "display" : "PREFEITURA MUNICIPAL DE GRACA ARANHA"
  },
  {
    "code" : "04384268000125",
    "display" : "MUNICIPIO DE CAJAZEIRAS DO PIAUI SECRETARIA DE SAUDE E PRO"
  },
  {
    "code" : "08999674000153",
    "display" : "MUNICIPIO DE SOUSA"
  },
  {
    "code" : "84745363000146",
    "display" : "MUNICIPIO DE PARECIS"
  },
  {
    "code" : "25209115000111",
    "display" : "MUNICIPIO DE MATIAS CARDOSO"
  },
  {
    "code" : "36350312000172",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS DO NORTE"
  },
  {
    "code" : "83102517000119",
    "display" : "UNIDADE DE SAUDE MENTAL INFANTO JUVENIL CAAT"
  },
  {
    "code" : "87613253000119",
    "display" : "PREFEITURA MUNICIPAL DE AJURICABA"
  },
  {
    "code" : "94436342000100",
    "display" : "MUNICIPIO DE MAQUINE"
  },
  {
    "code" : "45318995000171",
    "display" : "MUNICIPIO DE RIFAINA"
  },
  {
    "code" : "32697583000148",
    "display" : "MUNICIPIO DE NOVA IBIA"
  },
  {
    "code" : "46634598000171",
    "display" : "PREFEITURA DO MUNICIPIO DE TIETE"
  },
  {
    "code" : "46634101000115",
    "display" : "PREFEITURA MUNICIPAL DE BOTUCATU"
  },
  {
    "code" : "10221760000182",
    "display" : "PREFEITURA MUNICIPAL DE TRAIRAO"
  },
  {
    "code" : "04018560000124",
    "display" : "PREFEITURA MUNICIPAL DE XAPURI"
  },
  {
    "code" : "01612503000180",
    "display" : "PREFEITURA MUNICIPAL DE JOSENOPOLIS"
  },
  {
    "code" : "25063892000109",
    "display" : "PREFEITURA MUNICIPAL DE ARAGUANA"
  },
  {
    "code" : "16443632000160",
    "display" : "MUNICIPIO DE SAO JOSE DO JACUIPE"
  },
  {
    "code" : "00394544003010",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "63762025000142",
    "display" : "PREFEITURA MUNICIPAL DE ALTO PARAISO"
  },
  {
    "code" : "44430429000194",
    "display" : "MUNICIPIO DE NOVA INDEPENDENCIA"
  },
  {
    "code" : "09072455000197",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PEDRAS DE FOGO"
  },
  {
    "code" : "12264248000149",
    "display" : "PREFEITURA MUNICIPAL DE ROTEIRO"
  },
  {
    "code" : "59307595000175",
    "display" : "PREFEITURA MUNICIPAL DE SAO CAETANO DO SUL"
  },
  {
    "code" : "44518389000137",
    "display" : "MUNICIPIO DE GALIA"
  },
  {
    "code" : "22156676000101",
    "display" : "SECRETARIA DE ESTADO DE ADMINISTRACAO PENITENCIARIA"
  },
  {
    "code" : "35445485000101",
    "display" : "MUNICIPIO DE SANTA CRUZ DA BAIXA VERDE"
  },
  {
    "code" : "08999682000108",
    "display" : "MUNICIPIO DE SAO JOSE DA LAGOA TAPADA"
  },
  {
    "code" : "11286366000195",
    "display" : "MUNICIPIO DE TEREZINHA"
  },
  {
    "code" : "20279762000186",
    "display" : "SECRETARIA DE ESTADO DE RESSORCIALIZACAO E INCLUSAO SOCIAL"
  },
  {
    "code" : "09072430000193",
    "display" : "MUNICIPIO DE ITABAIANA"
  },
  {
    "code" : "12332995000177",
    "display" : "MUNICIPIO DE BRANQUINHA"
  },
  {
    "code" : "01375138000138",
    "display" : "PREFEITURA MUNICIPAL DE BRASNORTE"
  },
  {
    "code" : "01612686000134",
    "display" : "PREFEITURA MUNICIPAL DE CACIMBAS"
  },
  {
    "code" : "45686227000170",
    "display" : "MUNICIPIO DE NATIVIDADE DA SERRA"
  },
  {
    "code" : "83211433000113",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "08891541000169",
    "display" : "CENTRO DE ESPECIALIDADES ODONTOLOGICAS DO CAIANA"
  },
  {
    "code" : "03507548000110",
    "display" : "PREFEITURA MUNICIPAL DE VARZEA GRANDE"
  },
  {
    "code" : "04076733000160",
    "display" : "MUNICIPIO DE PLACIDO DE CASTRO"
  },
  {
    "code" : "08097008000120",
    "display" : "MUNICIPIO DE ACARI"
  },
  {
    "code" : "18404996000166",
    "display" : "PREFEITURA MUNICIPAL DE UMBURATIBA"
  },
  {
    "code" : "56900848000121",
    "display" : "MUNICIPIO DE SANTA ISABEL"
  },
  {
    "code" : "87691507000117",
    "display" : "MUNICIPIO DE CAPAO DO LEAO"
  },
  {
    "code" : "75740811000128",
    "display" : "MANOEL RIBAS PREFEITURA"
  },
  {
    "code" : "03184058000120",
    "display" : "PREFEITURA MUNICIPAL DE BRASILANDIA"
  },
  {
    "code" : "18677625000158",
    "display" : "MUNICIPIO DE ITAPEVA"
  },
  {
    "code" : "46634382000106",
    "display" : "PREFEITURA MUNICIPAL DE BURI"
  },
  {
    "code" : "95725057000164",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ITAIPULANDIA"
  },
  {
    "code" : "12207551000100",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DA CANOA"
  },
  {
    "code" : "45751435000106",
    "display" : "MUNICIPIO DE PAULINIA"
  },
  {
    "code" : "13858303000191",
    "display" : "MUNICIPIO DE IGUAI"
  },
  {
    "code" : "08184442000147",
    "display" : "MUNICIPIO DE GUAMARE"
  },
  {
    "code" : "76170257000153",
    "display" : "MUNICIPIO DE TIBAGI"
  },
  {
    "code" : "18244426000156",
    "display" : "PREFEITURA MUNICIPAL DE CANA VERDE"
  },
  {
    "code" : "04051207000146",
    "display" : "PREFEITURA MUNICIPAL DE MANOEL URBANO"
  },
  {
    "code" : "13195862000169",
    "display" : "MUNICIPIO DE RAFAEL JAMBEIRO"
  },
  {
    "code" : "01789301000109",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E VIGIALANCIA SANITARIA"
  },
  {
    "code" : "46634051000176",
    "display" : "MUNICIPIO DE VOTORANTIM"
  },
  {
    "code" : "01795483000120",
    "display" : "MUNICIPIO DE COLINAS DO TOCANTINS"
  },
  {
    "code" : "13658158000103",
    "display" : "MUNICIPIO DE ARATACA"
  },
  {
    "code" : "04216287000142",
    "display" : "MUNICIPIO DE BARROCAS"
  },
  {
    "code" : "01612477000190",
    "display" : "PREFEITURA MUNICIPAL DE IBIRACATU"
  },
  {
    "code" : "01131713000157",
    "display" : "PREFEITURA MUNICIPAL DE CERES"
  },
  {
    "code" : "08309239000150",
    "display" : "MUNICIPIO DE JANDAIRA"
  },
  {
    "code" : "18357079000178",
    "display" : "PREFEITURA MUNICIPAL DE DIVINO DAS LARANJEIRAS"
  },
  {
    "code" : "18414565000180",
    "display" : "MUNICIPIO DE PEDRA AZUL"
  },
  {
    "code" : "08885287000196",
    "display" : "PREFEITURA MUNICIPAL DE CATINGUEIRA"
  },
  {
    "code" : "76208487000164",
    "display" : "MUNICIPIO DE PALOTINA"
  },
  {
    "code" : "18013326000119",
    "display" : "PREFEITURA MUNICIPAL DE PORTEIRINHA"
  },
  {
    "code" : "83754044000134",
    "display" : "PREFEITURA MUNICIPAL DE CURITIBANOS"
  },
  {
    "code" : "13099395000173",
    "display" : "PREFEITURA MUN DE UMBAUBA"
  },
  {
    "code" : "13922604000137",
    "display" : "MUNICIPIO DE SEABRA"
  },
  {
    "code" : "01615421000190",
    "display" : "MUNICIPIO DE GOIABEIRA"
  },
  {
    "code" : "13805528000180",
    "display" : "MUNICIPIO DE MATA DE SAO JOAO"
  },
  {
    "code" : "22938757000163",
    "display" : "MUNICIPIO BOM JESUS DO TOCANTINS"
  },
  {
    "code" : "90484296000156",
    "display" : "PREFEITURA MUNICIPAL DE SANTO EXPEDITO DO SUL"
  },
  {
    "code" : "88768080000170",
    "display" : "PREFEITURA MUNICIPAL DE SAO GABRIEL"
  },
  {
    "code" : "02218683000183",
    "display" : "MUNICIPIO DE ACREUNA"
  },
  {
    "code" : "95422986000102",
    "display" : "PREFEITURA MUNICIPAL DE FAZENDA RIO GRANDE"
  },
  {
    "code" : "91574764000146",
    "display" : "PREFEITURA MUNICIPAL DE XV DE NOVEMBRO"
  },
  {
    "code" : "49576416000141",
    "display" : "PREFEITURA MUNICIPAL DE PENAPOLIS"
  },
  {
    "code" : "09159666000161",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA"
  },
  {
    "code" : "03342938000188",
    "display" : "PREFEITURA MUNICIPAL DE INOCENCIA"
  },
  {
    "code" : "13922554000198",
    "display" : "MUNICIPAL DE SOUTO SOARES"
  },
  {
    "code" : "11286341000191",
    "display" : "MUNICIPIO DE AGUAS BELAS"
  },
  {
    "code" : "07387392000132",
    "display" : "MUNICIPIO DE ARACOIABA"
  },
  {
    "code" : "10393593000157",
    "display" : "PREFEITURA MUNICIPAL DE ICAPUI"
  },
  {
    "code" : "07387509000188",
    "display" : "PREFEITURA MUNICIPAL DE ITAPIUNA"
  },
  {
    "code" : "07669682000179",
    "display" : "ACADEMIA DA SAUDE DE ICO"
  },
  {
    "code" : "08349060000126",
    "display" : "UNIDADE BASICA DE CASIMBA DE BAIXA"
  },
  {
    "code" : "08234155000102",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE TOUROS"
  },
  {
    "code" : "01617975000126",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "46634333000173",
    "display" : "FARMACIA DO MUNICIPIO DE SAO MIGUEL ARCANJO"
  },
  {
    "code" : "01616769000100",
    "display" : "MUNICIPIO DE SAO JOSE DOS BASILIOS"
  },
  {
    "code" : "46596235000199",
    "display" : "PREFEITURA MUNICIPAL DE SEVERINIA"
  },
  {
    "code" : "01612986000113",
    "display" : "PREFEITURA MUNICIPAL DE LOGRADOURO"
  },
  {
    "code" : "04505640000104",
    "display" : "PREFEITURA MUNICIPAL DE MARAA"
  },
  {
    "code" : "08789299000117",
    "display" : "PREFEITURA MUNICIPAL DE PIRPIRITUBA"
  },
  {
    "code" : "08764284000102",
    "display" : "MUNICIPIO DE SANTA HELENA"
  },
  {
    "code" : "01612511000127",
    "display" : "MUNICIPIO DE SANTO ANDRE"
  },
  {
    "code" : "08924052000166",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DE PIRANHAS"
  },
  {
    "code" : "12262713000102",
    "display" : "MUNICIPIO DE BARRA DE SANTO ANTONIO"
  },
  {
    "code" : "12332953000136",
    "display" : "MUNICIPIO DE MURICI"
  },
  {
    "code" : "13912084000181",
    "display" : "MUNICIPIO DE CORIBE"
  },
  {
    "code" : "13845086000103",
    "display" : "MUNICIPIO DE SERRINHA"
  },
  {
    "code" : "17005216000142",
    "display" : "CENTRO DE ATENCAO PSICOSSOCIAL"
  },
  {
    "code" : "88811922000120",
    "display" : "PREFEITURA MUNICIPAL DE GUAIBA"
  },
  {
    "code" : "12940254000179",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICROR DE MARACANAU CPSMM"
  },
  {
    "code" : "13798905000109",
    "display" : "MUNICIPIO DE OLIVEIRA DOS BREJINHOS"
  },
  {
    "code" : "84139633000175",
    "display" : "LABORATORIO MUNICIPAL DE ANALISES CLINICAS"
  },
  {
    "code" : "18428847000137",
    "display" : "PREFEITURA MUNICIPAL DE PIRAJUBA MG"
  },
  {
    "code" : "88814181000130",
    "display" : "MUNICIPIO DE OSORIO"
  },
  {
    "code" : "06742480000142",
    "display" : "MUNICIPIO DE QUIXELO"
  },
  {
    "code" : "25150364000189",
    "display" : "SUPERINTENDENCIA DO SISTEMA ESTADUAL DE ATENDIMENTO SOCIOEDU"
  },
  {
    "code" : "83899526000182",
    "display" : "UNIVERSIDADE FEDERAL DE SANTA CATARINA"
  },
  {
    "code" : "82777327000139",
    "display" : "MUNICIPIO DE SAO JOSE DO CERRITO"
  },
  {
    "code" : "13284658000114",
    "display" : "MUNICIPIO DE GUAJERU"
  },
  {
    "code" : "01612532000142",
    "display" : "MUNICIPIO DE PARARI"
  },
  {
    "code" : "13682398000135",
    "display" : "MUNICIPIO DE CAMACAN"
  },
  {
    "code" : "13769609000171",
    "display" : "PREFEITURA MUNICIPAL DE AIQUARA"
  },
  {
    "code" : "00955107000193",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE DE RIO CLARO"
  },
  {
    "code" : "00394544006388",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "14195333000128",
    "display" : "MUNICIPIO DE ITUBERA"
  },
  {
    "code" : "45270188000126",
    "display" : "MUNICIPIO DE MATAO"
  },
  {
    "code" : "16444804000110",
    "display" : "PREFEITURA MUNICIPAL DE SOBRADINHO"
  },
  {
    "code" : "46522967000134",
    "display" : "MUNICIPIO DE RIBEIRAO PIRES"
  },
  {
    "code" : "88117700000101",
    "display" : "MUNICIPIO DE SAO JERONIMO"
  },
  {
    "code" : "44534089000141",
    "display" : "MUNICIPIO DE SABINO"
  },
  {
    "code" : "83102780000108",
    "display" : "MUNICIPIO DE BENEDITO NOVO"
  },
  {
    "code" : "94436474000124",
    "display" : "MUNICIPIO DE XANGRI LA"
  },
  {
    "code" : "18306688000106",
    "display" : "MUNICIPIO DE IGUATAMA"
  },
  {
    "code" : "16854531000181",
    "display" : "MUNICIPIO DE OLIVEIRA"
  },
  {
    "code" : "15461510000133",
    "display" : "FUNDACAO UNIVERSIDADE FEDERAL DE MATO GROSSO DO SUL"
  },
  {
    "code" : "45709912000175",
    "display" : "PREFEITURA MUNICIPAL DE VIRADOURO"
  },
  {
    "code" : "95991287000175",
    "display" : "CENTRAL DE REGULACAO DO ACESSO"
  },
  {
    "code" : "00394544003796",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "02316537000190",
    "display" : "MUNICIPIO DE MINEIROS"
  },
  {
    "code" : "43142397000169",
    "display" : "SUPERINTENDENCIA DE CONTROLE DE ENDEMIAS SUCEN"
  },
  {
    "code" : "82939380000199",
    "display" : "MUNICIPIO DE JOACABA"
  },
  {
    "code" : "45343969000101",
    "display" : "MUNICIPIO DE PIRANGI"
  },
  {
    "code" : "18114264000131",
    "display" : "PREFEITURA MUNICIPAL DE ESPERA FELIZ"
  },
  {
    "code" : "06740278000181",
    "display" : "PREFEITURA MUNICIPAL DE BARBALHA"
  },
  {
    "code" : "59764472000163",
    "display" : "MUNICIPIO DE SAO JOAO DE IRACEMA"
  },
  {
    "code" : "08927105000100",
    "display" : "MUNICIPIO DE ARARUNA"
  },
  {
    "code" : "18291351000164",
    "display" : "PREFEITURA MUNICIPAL DE DIVINOPOLIS"
  },
  {
    "code" : "03022132000102",
    "display" : "MUNICIPIO DE AGUA BRANCA SECRETARIA MUNICIPA DE SAUDE"
  },
  {
    "code" : "63603625000168",
    "display" : "MUNICIPIO DE PORTO WALTER"
  },
  {
    "code" : "45660594000103",
    "display" : "PREFEITURA MUNICIPAL DE AURIFLAMA"
  },
  {
    "code" : "05363023000184",
    "display" : "PREFEITURA MUNICIPAL DE MAE DO RIO"
  },
  {
    "code" : "34925206000144",
    "display" : "PREFEITURA MUNICIPAL DE PORTO GRANDE"
  },
  {
    "code" : "01615423000189",
    "display" : "PREFEITURA MUNICIPAL DE LUISBURGO"
  },
  {
    "code" : "27165711000172",
    "display" : "PREFEITURA MUNICIPAL DE RIO NOVO DO SUL"
  },
  {
    "code" : "02433931000109",
    "display" : "SMS E MEIO AMBIENTE DE PAULISTANA"
  },
  {
    "code" : "10144426000172",
    "display" : "MUNICIPIO DE PARANATAMA"
  },
  {
    "code" : "10146371000130",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO"
  },
  {
    "code" : "13751102000190",
    "display" : "PREFEITURA MUNICIPAL DE ITAPETINGA"
  },
  {
    "code" : "78121878000172",
    "display" : "PREFEITURA MUNICIPAL DE CAFELANDIA"
  },
  {
    "code" : "10292209000120",
    "display" : "PREFEITURA MUNICIPAL DE SIRINHAEM"
  },
  {
    "code" : "13670203000137",
    "display" : "MUNICIPIO DE ERICO CARDOSO"
  },
  {
    "code" : "31723497000108",
    "display" : "MUNICIPIO DE VENDA NOVA DO IMIGRANTE"
  },
  {
    "code" : "94309291000148",
    "display" : "PREFEITURA MUNICIPAL DE NOVA SANTA RITA"
  },
  {
    "code" : "08749525000136",
    "display" : "PREFEITURA MUNICIPAL DE TAPEROA"
  },
  {
    "code" : "16418709000141",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "18303214000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MORRO DO PILAR"
  },
  {
    "code" : "28564177001705",
    "display" : "MUNICIPIO DE DUAS BARRAS"
  },
  {
    "code" : "46422408000152",
    "display" : "MUNICIPIO DE SANTA BARBARA DOESTE"
  },
  {
    "code" : "89814693000160",
    "display" : "MUNICIPIO DE SAO LEOPOLDO"
  },
  {
    "code" : "13678008000153",
    "display" : "MUNICIPIO DE RIO DO ANTONIO"
  },
  {
    "code" : "01616269000160",
    "display" : "PREFEITURA MUNICIPAL DE DAVINOPOLIS"
  },
  {
    "code" : "13830823000196",
    "display" : "PROGRAMA ACADEMIA DA SAUDE SFC"
  },
  {
    "code" : "07728421000182",
    "display" : "PREFEITURA MUNICIPAL DE SENADOR POMPEU"
  },
  {
    "code" : "04329736000169",
    "display" : "MUNICIPIO DE PARINTINS"
  },
  {
    "code" : "13891544000132",
    "display" : "PREFEITURA MUNICIPAL DE SAO GABRIEL"
  },
  {
    "code" : "01612493000183",
    "display" : "MUNICIPIO DE BONITO DE MINAS"
  },
  {
    "code" : "13758842000159",
    "display" : "MUNICIPIO DE WENCESLAU GUIMARAES"
  },
  {
    "code" : "10121515000101",
    "display" : "PREFEITURA MUNICIPAL DE BONITO"
  },
  {
    "code" : "89363642000169",
    "display" : "CENTRO DE ATENDIMENTO PARA O ENFRENTAMENTO DA COVID 19"
  },
  {
    "code" : "87344016000108",
    "display" : "UNIDADE BASICA E DE ATENCAO ESPECIALIZADA EM SAUDE DARY HOFF"
  },
  {
    "code" : "94706124000130",
    "display" : "MUNICIPIO DE TRAVESSEIRO"
  },
  {
    "code" : "10212447000188",
    "display" : "MUNICIPIO DE PALMARES"
  },
  {
    "code" : "95996104000104",
    "display" : "PREFEITURA MUNICIPAL DE MONTE CARLO"
  },
  {
    "code" : "13108535000122",
    "display" : "MUNICIPIO DE CARMOPOLIS"
  },
  {
    "code" : "88585518000185",
    "display" : "PROGRAMA DE SAUDE PRISIONAL"
  },
  {
    "code" : "12250999000106",
    "display" : "MUNICIPIO DE JACARE DOS HOMENS"
  },
  {
    "code" : "45781184000102",
    "display" : "PREFEITURA MUNICIPAL DE NOVA ODESSA"
  },
  {
    "code" : "04092680000171",
    "display" : "PREFEITURA MUNICIPAL DE PIMENTA BUENO"
  },
  {
    "code" : "39385927000122",
    "display" : "MUNICIPIO DE MARECHAL FLORIANO"
  },
  {
    "code" : "00007344000122",
    "display" : "CENTRO DE ATENDIMENTO PARA ENFRENTAMENTO A COVID 19"
  },
  {
    "code" : "11361201000130",
    "display" : "PREFEITURA MUNICPAL DE TERRA NOVA"
  },
  {
    "code" : "44441558000188",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "46634499000190",
    "display" : "MUNICIPIO DE BOITUVA"
  },
  {
    "code" : "11049848000121",
    "display" : "PREFEITURA MUNICIPAL DE POMBOS"
  },
  {
    "code" : "12888517000148",
    "display" : "PREFEITURA MUNICIPAL DE XEXEU"
  },
  {
    "code" : "55356653000108",
    "display" : "MUNICIPIO DE PRESIDENTE PRUDENTE"
  },
  {
    "code" : "13343967000118",
    "display" : "MUNICIPIO DE CANUDOS"
  },
  {
    "code" : "13761689000119",
    "display" : "MUNICIPIO DE CARAVELAS"
  },
  {
    "code" : "07615750000117",
    "display" : "PREFEITURA MUNICIPAL DE JAGUARUANA"
  },
  {
    "code" : "45944428000120",
    "display" : "MUNICIPIO DE MAIRINQUE"
  },
  {
    "code" : "02056778000148",
    "display" : "MUNICIPIO DE SAO SIMAO"
  },
  {
    "code" : "05990437000133",
    "display" : "PREFEITURA MUNICIPAL DE CALCOENE"
  },
  {
    "code" : "01611396000176",
    "display" : "MUNICIPIO DE BACABEIRA"
  },
  {
    "code" : "01552221000135",
    "display" : "MUNICIPIO DE RIBEIRAO DOS INDIOS"
  },
  {
    "code" : "01138957000161",
    "display" : "ACADEMIA DE SAUDE DE DIANOPOLIS"
  },
  {
    "code" : "07663941000154",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "57266025000159",
    "display" : "CENTRAL DE MEDICAMENTOS"
  },
  {
    "code" : "18301051000119",
    "display" : "PREFEITURA MUNICIPAL DE PERDIGAO"
  },
  {
    "code" : "77001329000100",
    "display" : "MUNICIPIO DE PIRAI DO SUL"
  },
  {
    "code" : "04632212000142",
    "display" : "CENTRO DE FISIOTERAPIA PRESIDENTE MEDICI"
  },
  {
    "code" : "41522178000180",
    "display" : "PREFEITURA MUNICIPAL DE BAIXA GRANDE DO RIBEIRO"
  },
  {
    "code" : "45302130000117",
    "display" : "MUNICIPIO DE SANTO ANTONIO DA ALEGRIA"
  },
  {
    "code" : "08754111000103",
    "display" : "PREFEITURA MUNICIPAL DE AREIA"
  },
  {
    "code" : "76417005000186",
    "display" : "MUNICIPIO DE CURITIBA"
  },
  {
    "code" : "13795786000122",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "41522376000143",
    "display" : "UMS DE COLONIA DO PIAUI"
  },
  {
    "code" : "25209149000106",
    "display" : "PREFEITURA MUNICIPAL DE JAIBA"
  },
  {
    "code" : "08148462000162",
    "display" : "MUNICIPIO DE ALEXANDRIA"
  },
  {
    "code" : "17710476000119",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO AVENTUREIRO"
  },
  {
    "code" : "31846892000170",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ITATIAIA"
  },
  {
    "code" : "15905342000128",
    "display" : "PREFEITURA MUNICIPAL DE JAPORA"
  },
  {
    "code" : "05149174000134",
    "display" : "PREFEITURA MUNICIPAL DE SANTA MARIA DO PARA"
  },
  {
    "code" : "12359535000132",
    "display" : "PREF MUNICIPAL DE GUAIUBA"
  },
  {
    "code" : "10091551000161",
    "display" : "PREFEITURA MUNICIPAL DE RIACHO DAS ALMAS"
  },
  {
    "code" : "18245167000188",
    "display" : "PREFEITURA MUNICIPAL DE TRES PONTAS"
  },
  {
    "code" : "18591149000158",
    "display" : "UNIDADE DE SAUDE DA FAMILIA LEILA RESENDE"
  },
  {
    "code" : "82561093000198",
    "display" : "UNIDADE BASICA DE SAUDE DA FAMILIA ARAUCARIA"
  },
  {
    "code" : "01612869000150",
    "display" : "PREFEITURA MUNICIPAL DE CERRITO"
  },
  {
    "code" : "45158532000190",
    "display" : "PREFEITURA MUNICIPAL DE IRAPUA"
  },
  {
    "code" : "01753843000121",
    "display" : "SMS"
  },
  {
    "code" : "80912124000182",
    "display" : "MUNICIPIO DE SAO MIGUEL DA BOA VISTA"
  },
  {
    "code" : "12200283000102",
    "display" : "PREFEITURA MUNICIPAL DE MESSIAS"
  },
  {
    "code" : "15359201000157",
    "display" : "PREFEITURA MUNICIPAL DE JUINA"
  },
  {
    "code" : "03180924000105",
    "display" : "VIGILANCIA EPIDEMIOLOGICA"
  },
  {
    "code" : "37420932000101",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE RIO DOS BOIS"
  },
  {
    "code" : "44477909000100",
    "display" : "PREFEITURA MUNICIPAL DE MARILIA"
  },
  {
    "code" : "27150556000110",
    "display" : "MUNICIPIO DE DOMINGOS MARTINS"
  },
  {
    "code" : "46223699000150",
    "display" : "PREFEITURA DA ESTANCIA TURISTICA DE PIRAJU"
  },
  {
    "code" : "01612215000126",
    "display" : "MUNICIPIO DE NOVA IPIXUNA"
  },
  {
    "code" : "12250056000183",
    "display" : "PREFEITURA MUNICIPAL DE BATALHA"
  },
  {
    "code" : "04283040000149",
    "display" : "PREFEITURA MUNICIPAL DE BARREIRINHA"
  },
  {
    "code" : "01613316000111",
    "display" : "MUNICIPIO DE MATO GROSSO"
  },
  {
    "code" : "10113736000120",
    "display" : "PREFEITURA MUNICIPAL DE FLORESTA"
  },
  {
    "code" : "13806567000100",
    "display" : "PREFEITURA MUNICIPAL DE CANSANCAO"
  },
  {
    "code" : "18307413000189",
    "display" : "MUNICIPIO DE DORES DE GUANHAES"
  },
  {
    "code" : "00697295000105",
    "display" : "SECRETARIA DE ESTADO DA SAUDE SUSAM"
  },
  {
    "code" : "18314617000147",
    "display" : "PREFEITURA MUNICIPAL DE CAPIM BRANCO"
  },
  {
    "code" : "05171681000174",
    "display" : "PREFEITURA DE MARAPANIM"
  },
  {
    "code" : "83102285000107",
    "display" : "PREFEITURA MUNICIPAL DE BALNEARIO CAMBORIU"
  },
  {
    "code" : "45307980000108",
    "display" : "MUNICIPIO DE CRISTAIS PAULISTA"
  },
  {
    "code" : "75359760000199",
    "display" : "PREFEITURA MUNICIPAL DE ARARUNA"
  },
  {
    "code" : "04394805000118",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "08637373000180",
    "display" : "PREFEITURA MUNICIPAL DE ABREU E LIMA"
  },
  {
    "code" : "18715417000104",
    "display" : "PREFEITURA MUNICIPAL DE JABOTICATUBAS"
  },
  {
    "code" : "76460526000116",
    "display" : "MUNICIPIO DE PLANALTO"
  },
  {
    "code" : "02545932000145",
    "display" : "MUNICIPIO DE ARRAIAL SECRETARIA DE SAUDE E SANEAMENTO"
  },
  {
    "code" : "08086662000138",
    "display" : "PREFEITURA MUNICIPAL DE JARDIM DO SERIDO"
  },
  {
    "code" : "08173502000126",
    "display" : "ACADEMIA DE SAUDE SEBASTIANA LEONCIO"
  },
  {
    "code" : "01612941000149",
    "display" : "MUNICIPIO DE MARIZOPOLIS"
  },
  {
    "code" : "12265468000197",
    "display" : "PREFEITURA MUNICIPAL DE JUNQUEIRO"
  },
  {
    "code" : "46522991000173",
    "display" : "MUNICIPIO DE JANDIRA"
  },
  {
    "code" : "82925652000100",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO BATISTA"
  },
  {
    "code" : "87599122000124",
    "display" : "PREFEITURA MUNICIPAL DE MARAU"
  },
  {
    "code" : "95954509000180",
    "display" : "MUNICIPIO DE BALNEARIO BARRA DO SUL"
  },
  {
    "code" : "01738780000134",
    "display" : "MUNICIPIO DE FORMOSA"
  },
  {
    "code" : "00299198000156",
    "display" : "UNIDADE BASICA DE SAUDE DA REGIAO SUL"
  },
  {
    "code" : "18584961000156",
    "display" : "MUNICIPIO DE IBIA"
  },
  {
    "code" : "07442981000176",
    "display" : "POSTO DE SAUDE DA BARRA II"
  },
  {
    "code" : "29138369000732",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "58993577000121",
    "display" : "PREFEITURA MUNICIPAL DE ARACARIGUAMA"
  },
  {
    "code" : "03238904000148",
    "display" : "LABORATORIO MUNICIPAL DE DERMATOLOGIA DE PORTO ESPERIDIAO"
  },
  {
    "code" : "01799683000151",
    "display" : "MUNICIPIO DE MUTUNOPOLIS"
  },
  {
    "code" : "18495812000110",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE JOAIMA"
  },
  {
    "code" : "88775390000112",
    "display" : "MUNICIPIO DE CRUZ ALTA"
  },
  {
    "code" : "24950495000188",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO VERDE"
  },
  {
    "code" : "06218572000128",
    "display" : "NUCLEO DE VACINA MUNICIPAL"
  },
  {
    "code" : "01613375000190",
    "display" : "PREFEITURA MUNICIPAL DE SETUBINHA"
  },
  {
    "code" : "13782461000105",
    "display" : "MUNICIPIO DE MACAUBAS"
  },
  {
    "code" : "03073699000108",
    "display" : "PREFEITURA MUNICIPAL DE NIOAQUE"
  },
  {
    "code" : "02221933000134",
    "display" : "MUNICIPIO DE MONSENHOR HIPOLITO SECRETARIA DE SAUDE"
  },
  {
    "code" : "06290858000114",
    "display" : "SECRETARIA EXECUTIVA DE RESSOCIALIZACAO"
  },
  {
    "code" : "02630576000168",
    "display" : "SMS DE BRASILEIRA"
  },
  {
    "code" : "75927582000155",
    "display" : "MUNICIPIO DE SANTO ANTONIO DO SUDOESTE"
  },
  {
    "code" : "12421137000107",
    "display" : "PREFEITURA MUNICIPAL DE SENADOR RUI PALMEIRA"
  },
  {
    "code" : "88489786000101",
    "display" : "MUNICIPIO DE SAO BORJA"
  },
  {
    "code" : "31796584000187",
    "display" : "MUNICIPIO DE AGUIA BRANCA"
  },
  {
    "code" : "76235753000148",
    "display" : "VIGILANCIA SANITARIA"
  },
  {
    "code" : "01219807000182",
    "display" : "PREFEITURA MUNICIPAL DE URUACU"
  },
  {
    "code" : "13784384000122",
    "display" : "PREFEITURA MUNICIPAL DE MARAGOGIPE"
  },
  {
    "code" : "18650945000114",
    "display" : "MUNICIPIO DE MONTE AZUL"
  },
  {
    "code" : "05995766000177",
    "display" : "MUNICIPIO DE MACAPA"
  },
  {
    "code" : "17243084000197",
    "display" : "SAE SERVICO DE ASSISTENCIA ESPECIALIZADA BALNEARIO RINCAO"
  },
  {
    "code" : "03507415000144",
    "display" : "ESTADO DE MATO GROSSO"
  },
  {
    "code" : "76178037000176",
    "display" : "MUNICIPIO DE GUARAPUAVA"
  },
  {
    "code" : "24852675000127",
    "display" : "MUNICIPIO DE RIO QUENTE"
  },
  {
    "code" : "07384407000109",
    "display" : "PREFEITURA MUNICIPAL DE PACAJUS"
  },
  {
    "code" : "10347888000197",
    "display" : "PREFEITURA MUNICIPAL DA INGAZEIRA"
  },
  {
    "code" : "83102798000100",
    "display" : "MUNICIPIO DE INDAIAL"
  },
  {
    "code" : "46634440000100",
    "display" : "MUNICIPIO DE ITU"
  },
  {
    "code" : "78680337000770",
    "display" : "UNIVERSIDADE ESTADUAL DO OESTE DO PARANA"
  },
  {
    "code" : "14212872000128",
    "display" : "PREFEITURA MUNICIPAL DE MAIRI"
  },
  {
    "code" : "48468284000171",
    "display" : "MUNICIPIO DE GUARARAPES"
  },
  {
    "code" : "08920571000156",
    "display" : "MUNICIPIO DE BOM SUCESSO"
  },
  {
    "code" : "22941355000118",
    "display" : "PREFEITURA MUNICIPAL DE TAILANDIA PA"
  },
  {
    "code" : "44518397000183",
    "display" : "PREFEITURA MUNICIPAL DE LUPERCIO"
  },
  {
    "code" : "04695284000139",
    "display" : "PREFEITURA MUNICIPAL DE ESPIGAO DO OESTE"
  },
  {
    "code" : "76245067000158",
    "display" : "MUNICIPIO DE BELA VISTA DO PARAISO"
  },
  {
    "code" : "18413187000110",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA DO ITUETO"
  },
  {
    "code" : "07982010000119",
    "display" : "MUNICIPIO DE NOVO ORIENTE"
  },
  {
    "code" : "46634374000160",
    "display" : "PREFEITURA MUNICIPAL DE ITABERA"
  },
  {
    "code" : "12207445000126",
    "display" : "MUNICIPIO DE TAQUARANA"
  },
  {
    "code" : "03452307000111",
    "display" : "MUNICIPIO DE ANASTACIO"
  },
  {
    "code" : "76977768000181",
    "display" : "MUNICIPIO DE PARANAVAI"
  },
  {
    "code" : "01067891000166",
    "display" : "PREFEITURA MUNICIPAL DE MONTE DO CARMO"
  },
  {
    "code" : "45371820000128",
    "display" : "MUNICIPIO DE SERTAOZINHO"
  },
  {
    "code" : "13646005000138",
    "display" : "MUNICIPIO DE ALAGOINHAS"
  },
  {
    "code" : "23066632000153",
    "display" : "MUNICIPIO DE TARTARUGALZINHO"
  },
  {
    "code" : "01614946000100",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO DO ROSARIO"
  },
  {
    "code" : "13635016000112",
    "display" : "MUNICIPIO DE PORTO SEGURO"
  },
  {
    "code" : "08204497000171",
    "display" : "MUNICIPIO DE EXTREMOZ"
  },
  {
    "code" : "29178233000160",
    "display" : "MUNICIPIO DE RESENDE"
  },
  {
    "code" : "18312983000167",
    "display" : "PREFEITURA MUNICIPAL DE CARMOPOLIS DE MINAS"
  },
  {
    "code" : "83102327000100",
    "display" : "MUNICIPIO DE PENHA"
  },
  {
    "code" : "14147946000190",
    "display" : "MUNICIPIO DE ITAJUIPE"
  },
  {
    "code" : "06441430000125",
    "display" : "PREFEITURA MUNICIPAL DE BALSAS"
  },
  {
    "code" : "46410866000171",
    "display" : "MUNICIPIO DE JAGUARIUNA"
  },
  {
    "code" : "12251450000136",
    "display" : "PREFEITURA MUNICIPAL DE MONTEIROPOLIS"
  },
  {
    "code" : "07807191000147",
    "display" : "MUNICIPIO DE QUIXERE"
  },
  {
    "code" : "02742341000168",
    "display" : "MUNICIPIO DE MORRO CABECA NO TEMPO SECRETARIA DE SAUDE"
  },
  {
    "code" : "75771253000168",
    "display" : "MUNICIPIO DE APUCARANA"
  },
  {
    "code" : "13912506000119",
    "display" : "MUNICIPIO DE SANTA MARIA DA VITORIA"
  },
  {
    "code" : "75771477000170",
    "display" : "MUNICIPIO DE LONDRINA"
  },
  {
    "code" : "13781364000106",
    "display" : "MUNICIPIO DE IBIPITANGA"
  },
  {
    "code" : "79372520000185",
    "display" : "MUNICIPIO DE VITOR MEIRELES"
  },
  {
    "code" : "83102830000157",
    "display" : "MUNICIPIO DE BARRA VELHA"
  },
  {
    "code" : "29111630000115",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E PROMOCAO SOCIAL"
  },
  {
    "code" : "01612918000154",
    "display" : "MUNICIPIO DE ARARICA"
  },
  {
    "code" : "04873600000115",
    "display" : "PREFEITURA MUNICIPAL DE AUGUSTO CORREA"
  },
  {
    "code" : "01613127000149",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA DO TOCANTINS"
  },
  {
    "code" : "87568911000106",
    "display" : "MUNICIPIO DE CANDELARIA"
  },
  {
    "code" : "29114121000146",
    "display" : "MUNICIPIO DE MIRACEMA"
  },
  {
    "code" : "83039842000184",
    "display" : "PREFEITURA MUNICIPAL DE VIDEIRA"
  },
  {
    "code" : "01611666000149",
    "display" : "MUNICIPIO DE MARITUBA"
  },
  {
    "code" : "08944092000170",
    "display" : "MUNICIPIO DE TAVARES"
  },
  {
    "code" : "04217647000120",
    "display" : "PREFEITURA MUNICIPAL DE CURVELANDIA"
  },
  {
    "code" : "13693122000152",
    "display" : "MUNICIPIO DE CASTRO ALVES"
  },
  {
    "code" : "16255077000142",
    "display" : "MUNICIPIO DE NOVO HORIZONTE"
  },
  {
    "code" : "16885485000188",
    "display" : "MUNICIPIO DE FRANCISCO DUMONT"
  },
  {
    "code" : "06553614000500",
    "display" : "MUNICIPIO DE MIGUEL ALVES"
  },
  {
    "code" : "87843819000107",
    "display" : "UNIDADE BASICA DE SAUDE CLAUDINO CAETANO MURARO"
  },
  {
    "code" : "12459632000105",
    "display" : "PREF M BARREIRA"
  },
  {
    "code" : "07735178000120",
    "display" : "MUNICIPIO DE TIANGUA"
  },
  {
    "code" : "44547305000193",
    "display" : "ESF VIII JARDIM DAS OLIVEIRAS"
  },
  {
    "code" : "14232086000192",
    "display" : "MUNICIPIO DE ARACI"
  },
  {
    "code" : "29051216000168",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE RIO CLARO"
  },
  {
    "code" : "04860854000107",
    "display" : "SECRETARIA MENICIPAL DE SAUDE"
  },
  {
    "code" : "87842233000110",
    "display" : "MUNICIPIO DE ANTONIO PRADO"
  },
  {
    "code" : "78486198000152",
    "display" : "CENTRAL DE REGULACAO DO ACESSO"
  },
  {
    "code" : "12224895000127",
    "display" : "MUNICIPIO DE DELMIRO GOUVEIA"
  },
  {
    "code" : "15023914000145",
    "display" : "MUNICIPIO DE ARAPUTANGA"
  },
  {
    "code" : "03015475000140",
    "display" : "SECRETARIA DE ESTADO DE JUSTICA E SEGURANCA PUBLICA MS"
  },
  {
    "code" : "00044834000107",
    "display" : "FARMACIA ATENCAO BASICA"
  },
  {
    "code" : "18308759000100",
    "display" : "MUNICIPIO DE PEDRA DO INDAIA"
  },
  {
    "code" : "06450191000170",
    "display" : "PREFEITURA MUNICIPAL DE ARAIOSES"
  },
  {
    "code" : "39560008000229",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "95595013000167",
    "display" : "PREFEITURA MUNICIPAL DE IGUATU"
  },
  {
    "code" : "83102400000135",
    "display" : "MUNICIPIO DE TRES BARRAS"
  },
  {
    "code" : "83026138000197",
    "display" : "MUNICIPIO DE DESCANSO"
  },
  {
    "code" : "05251632000141",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "06117709000158",
    "display" : "PREFEITURA MUNICIPAL DE CHAPADINHA"
  },
  {
    "code" : "08874695000142",
    "display" : "PREFEITURA MUNICIPAL DE SERRA BRANCA"
  },
  {
    "code" : "13753306000160",
    "display" : "MUNICIPIO DE CAMAMU"
  },
  {
    "code" : "01612292000186",
    "display" : "MUNICIPIO DE BENJAMIN CONSTANT DO SUL"
  },
  {
    "code" : "09071622000185",
    "display" : "MUNICIPIO DE LAGOA DE DENTRO"
  },
  {
    "code" : "41522384000190",
    "display" : "MUNICIPIO DE FARTURA DO PIAUI"
  },
  {
    "code" : "01612567000181",
    "display" : "MUNICIPIO DE BREJO DO PIAUI"
  },
  {
    "code" : "01215839000100",
    "display" : "MUNICIPIO DE AVELINOPOLIS"
  },
  {
    "code" : "12258141000198",
    "display" : "PREFEITURA MUNICIPAL DE OURO BRANCO"
  },
  {
    "code" : "18240135000190",
    "display" : "MUNICIPIO DE CARMO DA CACHOEIRA"
  },
  {
    "code" : "02070746000105",
    "display" : "PREFEITURA MUNICIPAL DE COLMEIA"
  },
  {
    "code" : "18715508000131",
    "display" : "MUNICIPIO DE CONTAGEM"
  },
  {
    "code" : "18017434000160",
    "display" : "MUNICIPIO DE CRISTALIA"
  },
  {
    "code" : "01615007000180",
    "display" : "PREFEITURA MUNICIPAL DE MONTE FORMOSO"
  },
  {
    "code" : "37465556000163",
    "display" : "PREFEITURA MUNICIPAL DE NOVA MONTE VERDE"
  },
  {
    "code" : "23444680000138",
    "display" : "PREFEITURA MUNICIPAL DE IBARETAMA"
  },
  {
    "code" : "83024257000100",
    "display" : "MUNICIPIO DE CONCORDIA"
  },
  {
    "code" : "02391654000119",
    "display" : "MUNICIPIO DE SAO MIGUEL DO ARAGUAIA"
  },
  {
    "code" : "83026765000128",
    "display" : "MUNICIPIO DE CAMPO ERE"
  },
  {
    "code" : "92453927000103",
    "display" : "PREFEITURA MUNICIPAL DE ENTRE RIOS DO SUL"
  },
  {
    "code" : "39485438000223",
    "display" : "MUNICIPIO DE BELFORD ROXO"
  },
  {
    "code" : "11294386000108",
    "display" : "UNIDADE DE PRONTO ATENDIMENTO DO IPOJUCA"
  },
  {
    "code" : "03162047000140",
    "display" : "JARDIM GABINETE DO PREFEITO"
  },
  {
    "code" : "01634030000112",
    "display" : "PREFEITURA MUNICIPAL DE SANTA TEREZINHA DO TOCANTINS"
  },
  {
    "code" : "13115381000104",
    "display" : "MUNICIPIO DE CANHOBA"
  },
  {
    "code" : "24772253000141",
    "display" : "MUNICIPIO DE TAPURAH"
  },
  {
    "code" : "19843929000100",
    "display" : "FUNDACAO HOSPITALAR DO ESTADO DE MINAS GERAIS"
  },
  {
    "code" : "82777319000192",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CAMPO BELO DO SUL"
  },
  {
    "code" : "04217786000154",
    "display" : "MUNICIPIO DE GOVERNADOR LINDENBERG"
  },
  {
    "code" : "01613202000171",
    "display" : "MUNICIPIO DE NOVA CASTILHO"
  },
  {
    "code" : "03755477000175",
    "display" : "PREFEITURA DE MIRASSOL DOESTE"
  },
  {
    "code" : "07654114000102",
    "display" : "PREFEITURA MUNICIPAL DE PORTEIRAS"
  },
  {
    "code" : "01598970000101",
    "display" : "MUNICIPIO DE SENADOR LA ROCQUE"
  },
  {
    "code" : "04144168000121",
    "display" : "PREFEITURA MUNICIPAL DE REDENCAO"
  },
  {
    "code" : "12264396000163",
    "display" : "MUNICIPIO DE BOCA DA MATA"
  },
  {
    "code" : "01616270000194",
    "display" : "PREFEITURA MUNICIPAL DE ALTO CAPARAO"
  },
  {
    "code" : "46634432000155",
    "display" : "PREFEITURA MUNICIPAL DE CABREUVA"
  },
  {
    "code" : "18398974000130",
    "display" : "MUNICIPIO DE NANUQUE"
  },
  {
    "code" : "36497352000141",
    "display" : "SMS DE PATY DO ALFERES"
  },
  {
    "code" : "45547403000193",
    "display" : "CENTRO DE ATENCAO PSICOSSOCIAL"
  },
  {
    "code" : "01612496000117",
    "display" : "MUNICIPIO DE GLAUCILANDIA"
  },
  {
    "code" : "32412819000748",
    "display" : "PREFEITURA MUNICIPAL DE VASSOURAS"
  },
  {
    "code" : "07679723000108",
    "display" : "PREFEITURA MUNICIPAL DE IPU"
  },
  {
    "code" : "08732174000150",
    "display" : "MUNICIPIO DE CUITE"
  },
  {
    "code" : "04838496000128",
    "display" : "PREFEITURA MUNICIPAL DE MONTE ALEGRE"
  },
  {
    "code" : "11097383000184",
    "display" : "PREFEITURA MUNICIPAL DE PAUDALHO"
  },
  {
    "code" : "45726742000137",
    "display" : "PREFEITURA MUNICIPAL DE ICEM"
  },
  {
    "code" : "82928656000133",
    "display" : "MUNICIPIO DE TUBARAO"
  },
  {
    "code" : "13882949000104",
    "display" : "MUNICIPIO DE ITAPARICA"
  },
  {
    "code" : "39228739000190",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CARDOSO MOREIRA"
  },
  {
    "code" : "84745017000168",
    "display" : "FUNDACAO DE HEMATOLOGIA E HEMOTERAPIA DO EST DE RO"
  },
  {
    "code" : "13891510000148",
    "display" : "PREFEITURA MUNICIAPAL DE JOAO DOURADO"
  },
  {
    "code" : "47842836000105",
    "display" : "MUNICIPIO DE FERNANDOPOLIS"
  },
  {
    "code" : "82939406000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CAPINZAL"
  },
  {
    "code" : "10145803000198",
    "display" : "MUNICIPIO DE SAO BENEDITO DO SUL"
  },
  {
    "code" : "13879390000163",
    "display" : "MUNICIPIO DE GENTIO DO OURO"
  },
  {
    "code" : "14043269000160",
    "display" : "MUNICIPIO DE RIACHAO DO JACUIPE"
  },
  {
    "code" : "04876710000130",
    "display" : "PREFEITURA MUNICIPAL DE CURRALINHO"
  },
  {
    "code" : "13694658000192",
    "display" : "MUNICIPIO DE PIRIPA"
  },
  {
    "code" : "75352062000161",
    "display" : "MUNICIPIO DE MUNHOZ DE MELLO"
  },
  {
    "code" : "82926544000143",
    "display" : "MUNICIPIO DE ORLEANS"
  },
  {
    "code" : "13231006000111",
    "display" : "MUNICIPIO DE VARZEA NOVA"
  },
  {
    "code" : "01602009000135",
    "display" : "PREFEITURA MUNICIPAL DE BRASILANDIA DE MINAS"
  },
  {
    "code" : "04178518000170",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CRUZ DO XINGU"
  },
  {
    "code" : "01611895000163",
    "display" : "MUNICIPIO DE SATUBINHA"
  },
  {
    "code" : "11285954000104",
    "display" : "PREFEITURA MUNICIPAL DE BOM CONSELHO"
  },
  {
    "code" : "01237403000111",
    "display" : "UNIDADE BASICA DE SAUDE LUIZ ROBERTO AGAPITO"
  },
  {
    "code" : "95590832000111",
    "display" : "ACADEMIA DA SAUDE DE PINHAL DE SAO BENTO"
  },
  {
    "code" : "22980643000181",
    "display" : "MUNICIPIO DE OURILANDIA DO NORTE"
  },
  {
    "code" : "24772188000154",
    "display" : "PREFEITURA MUNICIPAL DE MATUPA"
  },
  {
    "code" : "08439549000199",
    "display" : "MUNICIPIO DE CRAIBAS"
  },
  {
    "code" : "06217954000137",
    "display" : "PREFEITURA MUNICIPAL DE BARRERINHAS"
  },
  {
    "code" : "13694138000180",
    "display" : "MUNICIPIO DE CONDEUBA"
  },
  {
    "code" : "05193057000178",
    "display" : "MUNICIPIO DE PARAGOMINAS"
  },
  {
    "code" : "18315226000147",
    "display" : "FARMACIA DE MINAS DE PITANGUI"
  },
  {
    "code" : "03408911000140",
    "display" : "PREFEITURA MUNICIPAL DE POXOREU"
  },
  {
    "code" : "06553929000124",
    "display" : "MUNICIPIO DE PEDRO II"
  },
  {
    "code" : "92454826000149",
    "display" : "MUNICIPIO DE POUSO NOVO"
  },
  {
    "code" : "18385120000110",
    "display" : "PREFEITURA MUNICIPAL DE SIMONESIA"
  },
  {
    "code" : "90483066000172",
    "display" : "PREFEITURA MUNICIPAL DE ANDRE DA ROCHA"
  },
  {
    "code" : "13607494000119",
    "display" : "MUNICIPIO DE ANTONIO CARDOSO"
  },
  {
    "code" : "03947926000187",
    "display" : "PREFEITURA MUNICIPAL DE ARAGUAINHA"
  },
  {
    "code" : "46523296000126",
    "display" : "PREFEITURA MUNICIPAL DE SALESOPOLIS"
  },
  {
    "code" : "46186375000199",
    "display" : "PREFEITURA MUNICIPAL DE CAFELANDIA"
  },
  {
    "code" : "03507514000126",
    "display" : "MUNICIPIO DE NOSSA SENHORA DO LIVRAMENTO"
  },
  {
    "code" : "00394544010652",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "19243518000184",
    "display" : "MUNICIPIO DE SERICITA"
  },
  {
    "code" : "07684756000146",
    "display" : "PREFEITURA MUNICIPAL DE ARACATI"
  },
  {
    "code" : "12257762000157",
    "display" : "MUNICIPIO DE OLIVENCA"
  },
  {
    "code" : "76167733000187",
    "display" : "PREFEITURA MUNICIPAL DE SAPOPEMA"
  },
  {
    "code" : "03961246000118",
    "display" : "MUNICIPIO DE ACAUA SECRETARIA DE SAUDE E DE ASSISTENCIA SO"
  },
  {
    "code" : "18114223000145",
    "display" : "MUNICIPIO DE TOMBOS"
  },
  {
    "code" : "45195823000158",
    "display" : "MUNICIPIO DE SAO BENTO DO SAPUCAI"
  },
  {
    "code" : "63761993000134",
    "display" : "MUNICIPIO DE SERINGUEIRAS"
  },
  {
    "code" : "20622890000180",
    "display" : "MUNICIPIO DE GOVERNADOR VALADARES"
  },
  {
    "code" : "76282664000152",
    "display" : "MUNICIPIO DE PAICANDU"
  },
  {
    "code" : "82892274000105",
    "display" : "MUNICIPIO DE SAO JOSE"
  },
  {
    "code" : "18409243000143",
    "display" : "ESF JOSE CARLOS COELHO"
  },
  {
    "code" : "04914925000107",
    "display" : "MUNICIPIO DE CEREJEIRAS"
  },
  {
    "code" : "07655277000100",
    "display" : "MUNICIPIO DE MILAGRES"
  },
  {
    "code" : "46634135000100",
    "display" : "PREFEITURA MUNICIPAL DE ANHEMBI"
  },
  {
    "code" : "13460266000169",
    "display" : "MUNICIPAL DE VARZEDOL JOSE AUGUSTO"
  },
  {
    "code" : "88185020000125",
    "display" : "MUNICIPIO DE SAPUCAIA DOS SUL"
  },
  {
    "code" : "75688366000102",
    "display" : "MUNICIPIO DE PORTO VITORIA"
  },
  {
    "code" : "36292605000140",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE QUISSAMA"
  },
  {
    "code" : "00394544003958",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "18140780000130",
    "display" : "MUNICIPIO DE SANTA JULIANA"
  },
  {
    "code" : "16725392000196",
    "display" : "PREFEITURA MUNICIPAL DE ALVINOPOLIS"
  },
  {
    "code" : "02056760000146",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CACHOEIRA ALTA"
  },
  {
    "code" : "13858907000138",
    "display" : "MUNICIPIO DE PLANALTO"
  },
  {
    "code" : "05193073000160",
    "display" : "MUNICIPIO DE SAO MIGUEL DO GUAMA"
  },
  {
    "code" : "75904524000106",
    "display" : "MUNICIPIO DE CAMPO MOURAO"
  },
  {
    "code" : "01612832000121",
    "display" : "PREFEITURA MUNICIPAL DE ALTO ALEGRE DO PINDARE"
  },
  {
    "code" : "13913363000160",
    "display" : "MUNICIPIO DE MIGUEL CALMON"
  },
  {
    "code" : "83102319000155",
    "display" : "MUNICIPIO DE LUIZ ALVES"
  },
  {
    "code" : "19770288000101",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE DE ALVARENGA MG"
  },
  {
    "code" : "88811930000176",
    "display" : "MUNICIPIO DE BARRA DO RIBEIRO"
  },
  {
    "code" : "01125780000169",
    "display" : "PREFEITURA MUNICIPAL DE ARRAIAS"
  },
  {
    "code" : "05171939000132",
    "display" : "PREFEITURA MUNICIPAL DE CURUCA"
  },
  {
    "code" : "01612481000159",
    "display" : "POLO ACADEMIA DA SAUDE"
  },
  {
    "code" : "04012548000102",
    "display" : "MUNICIPIO DE CRUZEIRO DO SUL"
  },
  {
    "code" : "08995816000104",
    "display" : "SECRETARIA DE ESTADO DE ASSISTENCIA SOCIAL TRABALHO EMPREG"
  },
  {
    "code" : "03184041000173",
    "display" : "MUNICIPIO DE TRES LAGOAS"
  },
  {
    "code" : "44498988000136",
    "display" : "PREFEITURA MUNICIPAL DE BOCAINA"
  },
  {
    "code" : "75193516000107",
    "display" : "MUNICIPIO DE SAO JOAO DO TRIUNFO"
  },
  {
    "code" : "83931550000151",
    "display" : "POLICIA MILITAR DO ESTADO DE SANTA CATARINA"
  },
  {
    "code" : "07442825000105",
    "display" : "PREFEITURA MUNICIPAL DE JAGUARETAMA"
  },
  {
    "code" : "19455924000100",
    "display" : "CONSORCIO PUBLICO INTERMUNICIPAL DE SAUDE DA REDE DE URGENCI"
  },
  {
    "code" : "46223749000107",
    "display" : "PREFEITURA MUNICIPAL DE MANDURI"
  },
  {
    "code" : "07616162000106",
    "display" : "MUNICIPIO DE CAUCAIA"
  },
  {
    "code" : "17097791000112",
    "display" : "MUNICIPIO DE MONTALVANIA"
  },
  {
    "code" : "46189726000115",
    "display" : "PREFEITURA MUNICIPAL DE ITAPUI"
  },
  {
    "code" : "04271037000105",
    "display" : "PREFEITURA MUNICIPAL DE BARCELOS"
  },
  {
    "code" : "16443723000103",
    "display" : "MUNICIPIO DE QUIXABEIRA"
  },
  {
    "code" : "18017384000110",
    "display" : "MUNICIPIO DE TAIOBEIRAS"
  },
  {
    "code" : "13897111000194",
    "display" : "MUNICIPIO DE CAPELA DO ALTO ALEGRE"
  },
  {
    "code" : "16780795000138",
    "display" : "MUNICIPIO DE PESCARIA BRAVA"
  },
  {
    "code" : "08096372000175",
    "display" : "MUNICIPIO DE SERRA NEGRA DO NORTE"
  },
  {
    "code" : "01612692000191",
    "display" : "MUNICIPIO DE SAO JOSE DO BREJO DO CRUZ"
  },
  {
    "code" : "13607213000128",
    "display" : "MUNICIPIO DE AMELIA RODRIGUES"
  },
  {
    "code" : "13393152000143",
    "display" : "MUNICIPIO DE FATIMA"
  },
  {
    "code" : "13982624000101",
    "display" : "MUNICIPIO DE PINDAI"
  },
  {
    "code" : "13698782000126",
    "display" : "PREFEITURA MUNICIPAL DE QUIJINGUE"
  },
  {
    "code" : "13698766000133",
    "display" : "PREFEITURA MUNICIPAL DE MONTE SANTO"
  },
  {
    "code" : "04530044000184",
    "display" : "MUNICIPIO DE CARAUARI"
  },
  {
    "code" : "83102335000148",
    "display" : "MUNICIPIO DE BALNEARIO PICARRAS"
  },
  {
    "code" : "18188243000160",
    "display" : "MUNICIPIO DE CARMO DE MINAS"
  },
  {
    "code" : "87261509000176",
    "display" : "PREFEITURA MUNICIPAL DE ANTA GORDA"
  },
  {
    "code" : "15088800000183",
    "display" : "FUNDO MUNICIPAL DE RIO REAL"
  },
  {
    "code" : "24134488000108",
    "display" : "UNIVERSIDADE FEDERAL DE PERNAMBUCO"
  },
  {
    "code" : "25043449000168",
    "display" : "MUNICIPIO DE SAO VALERIO DA NATIVIDADE"
  },
  {
    "code" : "01126556000191",
    "display" : "PREFEITURA MUNICIPAL DE PARANA"
  },
  {
    "code" : "87334918000155",
    "display" : "MUNICIPIO DE VENANCIO AIRES"
  },
  {
    "code" : "05149166000198",
    "display" : "MUNICIPIO DE SALINOPOLIS"
  },
  {
    "code" : "95587622000174",
    "display" : "MUNICIPIO DE VIRMOND"
  },
  {
    "code" : "82892316000361",
    "display" : "ALMOXARIFADO DE MEDICAMENTOS MUNICIPIO DE PALHOCA"
  },
  {
    "code" : "29138344000143",
    "display" : "COORDENADORIA DE VIGILANCIA AMBIENTAL"
  },
  {
    "code" : "10462364000147",
    "display" : "PREFEITURA MUNICIPAL DE IPAPORANGA"
  },
  {
    "code" : "13098181000182",
    "display" : "PREFEITURA MUNICIPAL"
  },
  {
    "code" : "13800685000100",
    "display" : "MUNICIPIO DE CATU"
  },
  {
    "code" : "02534760000104",
    "display" : "MUNICIPIO DE CARAUBAS DO PIAUI SEC MUNICIPAL DE SAUDE TRA"
  },
  {
    "code" : "17709197000135",
    "display" : "MUNICIPIO DE ALEM PARAIBA"
  },
  {
    "code" : "60123072000158",
    "display" : "PREFEITURA MUNICIPAL DE NOVA CAMPINA"
  },
  {
    "code" : "46137436000128",
    "display" : "MUNICIPIO DE AVAI"
  },
  {
    "code" : "03239076000162",
    "display" : "MUNICIPIO DE SORRISO"
  },
  {
    "code" : "05149083000107",
    "display" : "MUNICIPIO DE BONITO"
  },
  {
    "code" : "08868515000110",
    "display" : "MUNICIPIO DE SAO MIGUEL DE TAIPU"
  },
  {
    "code" : "81140303000101",
    "display" : "MUNICIPIO DE ITAPOA"
  },
  {
    "code" : "36985455000150",
    "display" : "MUNICIPIO DE TEREZOPOLIS DE GOIAS"
  },
  {
    "code" : "24359333000170",
    "display" : "PREFEITURA MUNICIPAL DE SALINAS"
  },
  {
    "code" : "63762033000199",
    "display" : "CAF CENTRAL DE ABASTECIMENTO FARMACEUTICO"
  },
  {
    "code" : "07993439000101",
    "display" : "MUNICIPIO DE NOVA RUSSAS"
  },
  {
    "code" : "29111085000167",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CAMBUCI"
  },
  {
    "code" : "64614449000122",
    "display" : "FARMACIA MUNICIPAL DE TARUMA"
  },
  {
    "code" : "26867770000120",
    "display" : "NUCLEO DE VIGILANCIA EM SAUDE DE BURITI DE GOIAS"
  },
  {
    "code" : "57149775000140",
    "display" : "UNIMED SUL PAULISTA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "03903176000141",
    "display" : "MUNICIPIO DE DEODAPOLIS"
  },
  {
    "code" : "83102392000127",
    "display" : "CENTRAL DE REDE DE FRIO"
  },
  {
    "code" : "04282869000127",
    "display" : "MUNICIPIO DE MAUES"
  },
  {
    "code" : "08365850000103",
    "display" : "MUNICIPIO DE SAO JOSE DE MIPIBU"
  },
  {
    "code" : "55251185000107",
    "display" : "MUNICIPIO DE PRESIDENTE BERNARDES"
  },
  {
    "code" : "08883951000168",
    "display" : "MUNICIPIO DE TEIXEIRA"
  },
  {
    "code" : "27165604000144",
    "display" : "PREFEITURA MUNICIPAL DE APIACA"
  },
  {
    "code" : "04223461000184",
    "display" : "PREFEITURA MUNICIPAL DE GAMELEIRA DE GOIAS"
  },
  {
    "code" : "01753722000180",
    "display" : "MUNICIPIO DE GOIATUBA"
  },
  {
    "code" : "06008569000180",
    "display" : "MUNICIPIO DE AXIXA"
  },
  {
    "code" : "07891674000172",
    "display" : "PREFEITURA MUNICIPAL DE LIMOEIRO DO NORTE"
  },
  {
    "code" : "13109954000189",
    "display" : "MUNICIPIO DE SAUDE SANTA ROSA DE LIMA"
  },
  {
    "code" : "03568318000161",
    "display" : "CESI CENTRO DE ESPECIALIDADES EM SAUDE DE IGUATEMI"
  },
  {
    "code" : "01612634000168",
    "display" : "MUNICIPIO DE ESPIGAO ALTO DO IGUACU"
  },
  {
    "code" : "80869886000143",
    "display" : "ACADEMIA DE SAUDE DE SULINA"
  },
  {
    "code" : "03425170000106",
    "display" : "MUNICIPIO DE NORTELANDIA"
  },
  {
    "code" : "08294654000187",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO AVELINO"
  },
  {
    "code" : "01611489000109",
    "display" : "CAMPINA DO SIMAO"
  },
  {
    "code" : "29138302000102",
    "display" : "UNIDADE SAUDE DA FAMILIA BRISAMAR"
  },
  {
    "code" : "46482865000132",
    "display" : "PREFEITURA MUN DA E B DE ILHABELA"
  },
  {
    "code" : "06554042000665",
    "display" : "MUNICIPIO DE CANTO DO BURITI"
  },
  {
    "code" : "08358723000179",
    "display" : "MUNICIPIO DE CAMPO REDONDO"
  },
  {
    "code" : "10145225000190",
    "display" : "MUNICIPIO DE QUIPAPA"
  },
  {
    "code" : "27165554000790",
    "display" : "MUNICIPAL DE VILA VELHA"
  },
  {
    "code" : "36862621000121",
    "display" : "MUNICIPIO DE CIDADE OCIDENTAL"
  },
  {
    "code" : "07963861000114",
    "display" : "PREF MUN PACATUBA"
  },
  {
    "code" : "02807243000161",
    "display" : "MUNICIPIO DE ALTOS SECRETARIA DE SAUDE"
  },
  {
    "code" : "13128889000139",
    "display" : "PREFEITURA MUNICIPAL DE ITAPORANGA DAJUDA"
  },
  {
    "code" : "63441836000141",
    "display" : "MUNICIPIO DE SANTA RITA"
  },
  {
    "code" : "02236721000120",
    "display" : "CONSORCIO PUBLICO DA REGIAO NOROESTE CIM NOROESTE"
  },
  {
    "code" : "10105963000103",
    "display" : "MUNICIPIO DE BUIQUE"
  },
  {
    "code" : "06323208000128",
    "display" : "PREFEITURA MUNICIPAL DE IGARAPE GRANDE"
  },
  {
    "code" : "10110989000140",
    "display" : "MINICIPIO DE BARREIROS"
  },
  {
    "code" : "27165570000198",
    "display" : "MUNICIPIO DE CONCEICAO DO CASTELO"
  },
  {
    "code" : "18308775000194",
    "display" : "PREFEITURA MUNICIPAL DE CLAUDIO"
  },
  {
    "code" : "13115993000199",
    "display" : "PREFEITURA MUNICIPAL DE MALHADA DOS BOIS"
  },
  {
    "code" : "63386627000142",
    "display" : "POSTO DE SAUDE DE CROATA"
  },
  {
    "code" : "75687681000107",
    "display" : "PRONTO ATENDIMENTO DE GENERAL CARNEIRO"
  },
  {
    "code" : "01616684000113",
    "display" : "MUNICIPIO DE FORMOSA DA SERRA NEGRA"
  },
  {
    "code" : "09073628000191",
    "display" : "PS SAUDE SERROTE DE CIMA"
  },
  {
    "code" : "08999708000100",
    "display" : "MUNICIPIO DE NAZAREZINHO"
  },
  {
    "code" : "83102541000158",
    "display" : "MUNICIPIO DE PORTO UNIAO"
  },
  {
    "code" : "04056248000125",
    "display" : "MUNICIPIO DE SAO JOAO DA BALIZA"
  },
  {
    "code" : "01618402000117",
    "display" : "PREFITURA MUNICIPAL DE LAVANDEIRA"
  },
  {
    "code" : "45147733000191",
    "display" : "PREFEITURA MUNICIPAL DE NOVA GRANADA"
  },
  {
    "code" : "83102483000162",
    "display" : "UNIDADE SANITARIA CENTRO II"
  },
  {
    "code" : "13117601000120",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CEDRO DE SAO JOAO"
  },
  {
    "code" : "95815379000102",
    "display" : "DEPARTAMENTO DE VIGILANCIA EPIDEMIOLOGICA"
  },
  {
    "code" : "03579836000180",
    "display" : "MUNICIPIO DE ALTO ARAGUAIA"
  },
  {
    "code" : "64037815000128",
    "display" : "USF VER ANGELO BACCIN"
  },
  {
    "code" : "02963980000153",
    "display" : "CORPO DE BOMBEIROS MILITAR DO ESTADO DO AMAZONAS CBMAM"
  },
  {
    "code" : "82926569000147",
    "display" : "PREFEITURA MUNICIPAL DE GRAVATAL"
  },
  {
    "code" : "45226214000119",
    "display" : "MUNICIPIO DE PINDAMONHANGABA"
  },
  {
    "code" : "83102376000134",
    "display" : "CENTRAL MUNICIPAL DE REGULACAO DE VIDAL RAMOS"
  },
  {
    "code" : "08883217000107",
    "display" : "MUNICIPIO DE SAO JOSE DO SABUGI"
  },
  {
    "code" : "05055128000176",
    "display" : "UNIVERSIDADE FEDERAL DE CAMPINA GRANDE"
  },
  {
    "code" : "29115458000178",
    "display" : "MUNICIPIO DE CASIMIRO DE ABREU"
  },
  {
    "code" : "13646542000188",
    "display" : "MUNICIPIO DE APORA"
  },
  {
    "code" : "01612650000150",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS DO CARIRI"
  },
  {
    "code" : "24651234000167",
    "display" : "PREFEITURA MUNICIPAL DE SONORA"
  },
  {
    "code" : "03452315000168",
    "display" : "PREFEITURA MUNICIPAL DE MIRANDA"
  },
  {
    "code" : "03648540000174",
    "display" : "PREFEITURA MUNICIPAL DE DIAMANTINO"
  },
  {
    "code" : "01613940000119",
    "display" : "MUNICIPIO DE ABADIA DE GOIAS"
  },
  {
    "code" : "45324290000167",
    "display" : "MUNICIPIO DE IGARAPAVA"
  },
  {
    "code" : "08882862000105",
    "display" : "UNIDADE DE VIGILANCIA SANITARIA SAO JOSE DO BONFIM"
  },
  {
    "code" : "18192260000171",
    "display" : "MUNICIPIO DE LAGAMAR"
  },
  {
    "code" : "12333761000144",
    "display" : "MUNICIPIO DE MAR VERMELHO"
  },
  {
    "code" : "29115441000110",
    "display" : "MUNICIPIO DE TRAJANO DE MORAES"
  },
  {
    "code" : "76416932000181",
    "display" : "SECRETARIA DE ESTADO DA SEGURANCA PUBLICA E ADMINISTRACAO PE"
  },
  {
    "code" : "13780770000146",
    "display" : "MUNICIPIO DE BOQUIRA"
  },
  {
    "code" : "83074294000123",
    "display" : "AMBULATORIO DE SAUDE MENTAL"
  },
  {
    "code" : "88594999000195",
    "display" : "MUNICIPIO DE GARIBALDI"
  },
  {
    "code" : "14216238000163",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO ALEXANDRE"
  },
  {
    "code" : "07963515000136",
    "display" : "MUNICIPIO DE BOA VIAGEM"
  },
  {
    "code" : "01612336000178",
    "display" : "MUNICIPIO DE MARACACUME"
  },
  {
    "code" : "24851479000138",
    "display" : "PREFEITURA MUNICIPAL DE MARIANOPOLIS"
  },
  {
    "code" : "12333753000106",
    "display" : "MUNICIPIO DE CAPELA"
  },
  {
    "code" : "75963850000194",
    "display" : "MUNICIPIO DE TEIXEIRA SOARES"
  },
  {
    "code" : "18306647000101",
    "display" : "MUNICIPIO DE DORESOPOLIS"
  },
  {
    "code" : "48664304000180",
    "display" : "MUNICIPIO DE GUARIBA"
  },
  {
    "code" : "32556060000181",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE DE NITEROI"
  },
  {
    "code" : "83009860000113",
    "display" : "MUNICIPIO XANXERE"
  },
  {
    "code" : "11286358000149",
    "display" : "PREFEITURA MUNICIPAL DAS CORRENTES"
  },
  {
    "code" : "78200482000110",
    "display" : "MUNICIPIO DE SARANDI"
  },
  {
    "code" : "08993909000108",
    "display" : "PREFEITURA MUNICIPAL DE ESPERANCA"
  },
  {
    "code" : "45746120000170",
    "display" : "PREFEITURA MUNICIPAL DE SUD MENNUCCI"
  },
  {
    "code" : "08294670000170",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01612375000175",
    "display" : "MUNICIPIO DE CAICARA DO NORTE"
  },
  {
    "code" : "14217327000124",
    "display" : "MUNICIPIO DE PAULO AFONSO"
  },
  {
    "code" : "76919083000189",
    "display" : "PREFEITURA MUNICIPAL DE SIQUEIRA CAMPOS"
  },
  {
    "code" : "75687954000113",
    "display" : "SMS DE PAULA FREITAS"
  },
  {
    "code" : "12228375000192",
    "display" : "MUNICIPIO DE IGACI"
  },
  {
    "code" : "08924011000170",
    "display" : "MUNICIPIO DE MONTE HOREBE"
  },
  {
    "code" : "10105955000167",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ARCOVERDE"
  },
  {
    "code" : "11361888000104",
    "display" : "PREFEITURA MUNICIPAL DE MACAPARANA"
  },
  {
    "code" : "88488366000100",
    "display" : "PREFEITURA MUNICIPAL DE SANTA MARIA"
  },
  {
    "code" : "87896882000101",
    "display" : "MUNICIPIO DE SAO FRANCISCO DE ASSIS"
  },
  {
    "code" : "03214160000121",
    "display" : "PREFEITURA MUNICIPAL"
  },
  {
    "code" : "83102681000207",
    "display" : "MUNICIPIO DE POUSO REDONDO"
  },
  {
    "code" : "25061789000111",
    "display" : "MUNICIPIO DE PRAIA NORTE"
  },
  {
    "code" : "76022508000152",
    "display" : "PREFEITURA MUNICIPAL DE GUARAQUECABA"
  },
  {
    "code" : "18385088000172",
    "display" : "MUNICIPIO DE MANHUACU"
  },
  {
    "code" : "16445876000181",
    "display" : "PREFEITURA MUNICIPAL DE MULUN GU DO MORRO"
  },
  {
    "code" : "13586538000171",
    "display" : "SECRETARIA DE ESTADO DA JUSTICA E CIDANIA"
  },
  {
    "code" : "12542767000121",
    "display" : "PREFEITURA MUNICIPAL DE ARAME"
  },
  {
    "code" : "37420916000100",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DO TOCANTINS"
  },
  {
    "code" : "25043530000148",
    "display" : "MUNICIPIO DE CEZARINA"
  },
  {
    "code" : "18602037000155",
    "display" : "PREFEITURA MUNICIPAL DE SAO GOTARDO"
  },
  {
    "code" : "78069143000147",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ALTAMIRA DO PARANA"
  },
  {
    "code" : "08917106000166",
    "display" : "PREFEITURA MUNICIPAL DE MARI"
  },
  {
    "code" : "10221745000134",
    "display" : "MUNICIPIO DE JACARECANGA"
  },
  {
    "code" : "08923989000117",
    "display" : "MUNICIPIO DE BOM JESUS"
  },
  {
    "code" : "26139790000184",
    "display" : "PREFEITURA MUNICIPAL DE FERVEDOURO"
  },
  {
    "code" : "04629697000115",
    "display" : "MUNICIPIO DE RIO PRETO DA EVA"
  },
  {
    "code" : "01612484000192",
    "display" : "MUNICIPIO DE SANTO ANTONIO DO RETIRO"
  },
  {
    "code" : "01612341000180",
    "display" : "MUNICIPIO DE CUITE DE MAMANGUAPE"
  },
  {
    "code" : "16418717000198",
    "display" : "MUNICIPIO DE CAETANOS"
  },
  {
    "code" : "46634168000150",
    "display" : "ESF IX DR ROBERTO MAZZITELLI FELISBERTO"
  },
  {
    "code" : "46599825000175",
    "display" : "PREFEITURA MUNICIPAL DE CARDOSO"
  },
  {
    "code" : "76285345000109",
    "display" : "MUNICIPIO DE MANDAGUARI"
  },
  {
    "code" : "80912140000175",
    "display" : "CENTRAL DE REGULACAO DO ACESSO DE SANTA HELENA"
  },
  {
    "code" : "17749896000109",
    "display" : "CENTRO DE ESPECIALIDADES MEDICAS DR NICOLAU CARVALHO ESTEVES"
  },
  {
    "code" : "13795380000140",
    "display" : "MUNICIPIO DE MUNDO NOVO"
  },
  {
    "code" : "01740422000166",
    "display" : "MUNICIPIO DE PLANALTINA"
  },
  {
    "code" : "08362287000101",
    "display" : "MUNICIPIO DE ESPIRITO SANTO"
  },
  {
    "code" : "01611858000155",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "34593541000192",
    "display" : "MUNICIPIO DE URUARA"
  },
  {
    "code" : "01609497000102",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CARAPEBUS"
  },
  {
    "code" : "13845896000151",
    "display" : "MUNICIPIO DE VALENTE"
  },
  {
    "code" : "83102814000164",
    "display" : "MUNICIPIO DE RODEIO"
  },
  {
    "code" : "83021840000168",
    "display" : "CENTRAL DE REGULACAO DO ACESSO"
  },
  {
    "code" : "88000906000157",
    "display" : "MUNICIPIO DE ALVORADA"
  },
  {
    "code" : "00097857000171",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO DESCOBERT0"
  },
  {
    "code" : "06002372000133",
    "display" : "PREFEITURA MUNICIPAL DE ANAJATUBA"
  },
  {
    "code" : "00394544010490",
    "display" : "DISTRITO SANITARIO ESPECIALINDIGENA DO ALTO RIO NEGRO"
  },
  {
    "code" : "46523197000144",
    "display" : "PREFEITURA DE FERRAZ DE VASCONCELOS"
  },
  {
    "code" : "09148727000195",
    "display" : "MUNICPIO DE PIANCO"
  },
  {
    "code" : "04827493000199",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13115910000161",
    "display" : "PREFEITURA MUNICIPAL DE JAPOATA"
  },
  {
    "code" : "04275687000129",
    "display" : "ALBERT SABIN HOSPITAL E MATERNIDADE LTDA"
  },
  {
    "code" : "23041478000165",
    "display" : "PREFEITURA MUNICIPAL DE ALENQUER"
  },
  {
    "code" : "40352957000111",
    "display" : "LABS ECOLABPATOLOGIA CLINICA S A"
  },
  {
    "code" : "27001049000115",
    "display" : "LABS CARDIOLAB EXAMES COMPLEMENTARES LTDA"
  },
  {
    "code" : "08294662000123",
    "display" : "PREFEITURA MUNICIPAL DO ASSU"
  },
  {
    "code" : "01189497000109",
    "display" : "PREFEITURA MUNICIPAL DE PIUM"
  },
  {
    "code" : "06554323000103",
    "display" : "SMS DE ALTO LONGA"
  },
  {
    "code" : "01807487000181",
    "display" : "SMS E MEIO AMBIENTE DE MATIAS OLIMPIO"
  },
  {
    "code" : "03168626000108",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE TAMBORIL DO PIAUI"
  },
  {
    "code" : "01586717000120",
    "display" : "MUNICIPIO DE VALENCA DO PIAUI SECRETARIA DE SAUDE E MEIO A"
  },
  {
    "code" : "13647854000106",
    "display" : "MUNICIPIO DE OLINDINA"
  },
  {
    "code" : "13117320000178",
    "display" : "PREFEITURA MUN DE PROPRIA"
  },
  {
    "code" : "11111771000172",
    "display" : "FUNDO MUNICIPAL DA SAUDE DE CERES"
  },
  {
    "code" : "13104740000110",
    "display" : "PREFEITURA MUNICIPAL DE ITABAIANA"
  },
  {
    "code" : "01613731000175",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA GRANDE"
  },
  {
    "code" : "18025890000151",
    "display" : "PREFEITURA MUNICIPAL DE BRASOPOLIS"
  },
  {
    "code" : "01587109000130",
    "display" : "MUNICIPIO DE LEME DO PRADO"
  },
  {
    "code" : "04477782000105",
    "display" : "PREFEITURA MUNICIPAL DE URUCARA"
  },
  {
    "code" : "27165190000153",
    "display" : "MUNICIPIO DE GUARAPARI"
  },
  {
    "code" : "61486650000183",
    "display" : "DIAGNOSTICOS DA AMERICA S A"
  },
  {
    "code" : "08348971000139",
    "display" : "PREFEITURA MUNICIPAL DE MOSSORO"
  },
  {
    "code" : "94726320000177",
    "display" : "UBS PORTO SOBERBO VILA"
  },
  {
    "code" : "13907373000192",
    "display" : "MUNICIPIO DE ENCRUZILHADA"
  },
  {
    "code" : "14105704000133",
    "display" : "MUNICIPIO DE BRUMADO"
  },
  {
    "code" : "15180714000104",
    "display" : "UNIVERSIDADE FEDERAL DA BAHIA"
  },
  {
    "code" : "10106219000123",
    "display" : "MUNICIPIO DE INAJA"
  },
  {
    "code" : "06229975000172",
    "display" : "MUNICIPIO DE BOM JARDIM"
  },
  {
    "code" : "42498691000900",
    "display" : "SEAP CGSP RJ AMB PENITENCIARIA GABRIEL FERREIRA CASTILHO"
  },
  {
    "code" : "18666750000162",
    "display" : "PREFEITURA MUNICIPAL DE ITAMONTE"
  },
  {
    "code" : "18404921000185",
    "display" : "PREFEITURA MUNICIPAL DE MACHACALIS"
  },
  {
    "code" : "76178011000128",
    "display" : "MUNICIPIO DE PINHAO"
  },
  {
    "code" : "62268487000145",
    "display" : "CECINSP CENTRO DE CIR NEURO DE SAO PAULO SS LTDA"
  },
  {
    "code" : "18629840000183",
    "display" : "PREFEITURA MUNICIPAL DE POCOS DE CALDAS"
  },
  {
    "code" : "06554455000640",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "00753551000126",
    "display" : "SMS DE COLONIA DO PIAUI"
  },
  {
    "code" : "01865085000133",
    "display" : "SMS DE SAO RAIMUNDO NONATO"
  },
  {
    "code" : "02366381000152",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "88604897000103",
    "display" : "PREFEITURA MUNICIPAL DE CACEQUI"
  },
  {
    "code" : "88120662000146",
    "display" : "ACADEMIA DE SAUDE JOSE DA LUZ"
  },
  {
    "code" : "82804212000196",
    "display" : "MUNICIPIO DE AGUAS DE CHAPECO"
  },
  {
    "code" : "35049097000101",
    "display" : "MUNICIPIO DE CATUNDA"
  },
  {
    "code" : "05058466000161",
    "display" : "MUNICIPIO DE BENEVIDES"
  },
  {
    "code" : "28615557000156",
    "display" : "MUNICIPIO DE ITACARA"
  },
  {
    "code" : "83102426000183",
    "display" : "MUNICIPIO DE DONA EMMA"
  },
  {
    "code" : "26753137000100",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DA CONFUSAO"
  },
  {
    "code" : "10106268000166",
    "display" : "MUNICIPIO DE VENTUROSA"
  },
  {
    "code" : "11941767000131",
    "display" : "SECRETARIA DE SAUDE DE ANANINDEUA"
  },
  {
    "code" : "07673114000141",
    "display" : "MUNICIPIO DE VARJOTA"
  },
  {
    "code" : "08113631000129",
    "display" : "MUNICIPIO DE PARAZINHO"
  },
  {
    "code" : "13845466000130",
    "display" : "MUNICIPIO DE TEOFILANDIA"
  },
  {
    "code" : "18675926000142",
    "display" : "MUNICIPIO DE SENADOR JOSE BENTO"
  },
  {
    "code" : "06896534000124",
    "display" : "PREFEITURA MUNICIPAL DE SUCUPIRA DO NORTE"
  },
  {
    "code" : "07598709000180",
    "display" : "CENTRO DE SAUDE DE AROEIRA"
  },
  {
    "code" : "87612826000190",
    "display" : "MUNICIPIO DE INDEPENDENCIA"
  },
  {
    "code" : "07911696000157",
    "display" : "NUCLEO DE REGULACAO"
  },
  {
    "code" : "83102657000197",
    "display" : "MUNICIPIO DE LAURENTINO"
  },
  {
    "code" : "06179402000181",
    "display" : "MUNICIPIO DE PENALVA"
  },
  {
    "code" : "08144792000180",
    "display" : "MUNICIPIO DE SERRINHA"
  },
  {
    "code" : "37275823000130",
    "display" : "MUNICIPIO DE SANTO ANTONIO DA BARRA"
  },
  {
    "code" : "25041005000193",
    "display" : "MINICIPIO DE NOVO PLANALTO"
  },
  {
    "code" : "11361219000132",
    "display" : "MUNICIPIO DE CEDRO"
  },
  {
    "code" : "16445843000131",
    "display" : "MUNICIPIO DE ITAGUACU DA BAHIA"
  },
  {
    "code" : "45358249000101",
    "display" : "MUNICIPIO DE SAO CARLOS"
  },
  {
    "code" : "82909409000190",
    "display" : "MUNICIPIO DE IMBITUBA"
  },
  {
    "code" : "18385146000168",
    "display" : "MUNICIPIO DE SANTANA DO MANHUACU"
  },
  {
    "code" : "25086844000128",
    "display" : "ACADEMIA DE SAUDE DE SANTA TEREZA DO TOCANTINS"
  },
  {
    "code" : "04173952000168",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS DO ARAGUAIA"
  },
  {
    "code" : "02542538000153",
    "display" : "MUNICIPIO DE CARMO DO RIO VERDE"
  },
  {
    "code" : "02056737000151",
    "display" : "MUNICIPIO DE QUIRINOPOLIS"
  },
  {
    "code" : "01613956000121",
    "display" : "PREFEITURA DE SAO PEDRO DA AGUA BRANCA"
  },
  {
    "code" : "18308742000144",
    "display" : "PREFEITURA MUNICIPAL DE ITAPECERICA"
  },
  {
    "code" : "25063884000154",
    "display" : "MUNICIPIO DE ARAGOMINAS"
  },
  {
    "code" : "31796626000180",
    "display" : "MUNICIPIO DE AGUA DOCE DO NORTE"
  },
  {
    "code" : "07000300000110",
    "display" : "PREFEITURA MUNICIPAL DE JOAO LISBOA"
  },
  {
    "code" : "15329734000196",
    "display" : "FUNDACAO PUBLICA DE SAUDE DE VITORIA DA CONQUISTA"
  },
  {
    "code" : "08685528000153",
    "display" : "UNIDADE DE INTERNACAO DE SANTA MARIA"
  },
  {
    "code" : "12342671000110",
    "display" : "PREFEITURA MUNICIPAL DE SAO LUIZ DO QUITUNDE"
  },
  {
    "code" : "95684510000131",
    "display" : "MUNICIPIO DE MATO RICO"
  },
  {
    "code" : "08349011000193",
    "display" : "PREFEITURA MUNICIPAL DE APODI"
  },
  {
    "code" : "08997611000168",
    "display" : "MUNICIPIO DE LAGOA SECA"
  },
  {
    "code" : "13120225000123",
    "display" : "PREFEITURA MUNICIPAL DE CANINDE DE SAO FRANCISCO"
  },
  {
    "code" : "82928706000182",
    "display" : "MUNICIPIO DE LAGUNA"
  },
  {
    "code" : "01592473000198",
    "display" : "PREFEITURA MUNICIPAL DE PIMENTEIRAS DO OESTE"
  },
  {
    "code" : "01609408000128",
    "display" : "MUNICIPIO DE MARATAIZES"
  },
  {
    "code" : "64487614000122",
    "display" : "PREFEITURA MUNICIPAL DE JUATUBA"
  },
  {
    "code" : "45128816000133",
    "display" : "MUNICIPIO DE TABAPUA"
  },
  {
    "code" : "04056206000194",
    "display" : "MUNICIPIO DE ALTO ALEGRE"
  },
  {
    "code" : "03501509000106",
    "display" : "MUNICIPIO DE CAMPO GRANDE"
  },
  {
    "code" : "03741675000180",
    "display" : "FUNDACAO HOSPITALAR DE ELDORADO MS"
  },
  {
    "code" : "02930318000105",
    "display" : "MUNICIPIO DE SEBASTIAO LEAL SECRETARIA DE SAUDE"
  },
  {
    "code" : "14215826000182",
    "display" : "PREFEITURA MUNICIPAL DE PARIPIRANGA"
  },
  {
    "code" : "07732670000141",
    "display" : "MUNICIPIO DE CARNAUBAL"
  },
  {
    "code" : "18404889000138",
    "display" : "MUNICIPIO DE NOVO CRUZEIRO"
  },
  {
    "code" : "46137444000174",
    "display" : "PREFEITURA MUNICIPAL DE AGUDOS"
  },
  {
    "code" : "87489910000168",
    "display" : "MUNICIPIO DE SAO PEDRO DO SUL"
  },
  {
    "code" : "08348997000187",
    "display" : "PREFEITURA DE ALMINO AFONSO"
  },
  {
    "code" : "01612512000171",
    "display" : "MUNICIPIO DE BARAUNA"
  },
  {
    "code" : "45741659000137",
    "display" : "MUNICIPIO DE SAO JOSE DO RIO PARDO"
  },
  {
    "code" : "15718459000100",
    "display" : "SAMU NOROESTE"
  },
  {
    "code" : "08927915000159",
    "display" : "PREFEITURA MUNICIPAL DE BANANEIRAS"
  },
  {
    "code" : "01617317000134",
    "display" : "PREFEITURA MUNICIPAL DE SAPUCAIA"
  },
  {
    "code" : "02125227000199",
    "display" : "PREFEITURA MUNICIPAL DE ARAGARCAS"
  },
  {
    "code" : "85361863000147",
    "display" : "MUNICIPIO DE PALMITOS"
  },
  {
    "code" : "06554877000534",
    "display" : "MUNICIPIO DE MONSENHOR GIL"
  },
  {
    "code" : "22705248000190",
    "display" : "MUNICIPIO DE SAO JOAO DO MANTENINHA"
  },
  {
    "code" : "10150068000100",
    "display" : "PREFEITURA MUNICIPAL DO CONDADO"
  },
  {
    "code" : "76105618000188",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO LARGO"
  },
  {
    "code" : "88756879000147",
    "display" : "POLICLINICA DE ESPECIALIDADES SFPAULA"
  },
  {
    "code" : "95952230000167",
    "display" : "MUNICIPIO DE BRACO DO TROMBUDO"
  },
  {
    "code" : "82939448000130",
    "display" : "MUNICIPIO DE IBICARE"
  },
  {
    "code" : "04477634000190",
    "display" : "PREFEITURA MUNICIPAL DE SILVES"
  },
  {
    "code" : "43976166000150",
    "display" : "PREFEITURA MUNICIPAL DE AMERICO BRASILIENSE"
  },
  {
    "code" : "01601303000122",
    "display" : "PREFEITURA MUNICIPAL DE BURITIRANA"
  },
  {
    "code" : "13796289000149",
    "display" : "MUNICIPIO DE JAGUARIPE"
  },
  {
    "code" : "03239027000120",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "07891658000180",
    "display" : "PREFEITURA MUNICIPAL DE IRACEMA"
  },
  {
    "code" : "67996363000108",
    "display" : "PREFEITURA MUNICIPAL DE ENGENHEIRO COELHO"
  },
  {
    "code" : "76105584000121",
    "display" : "MUNICIPIO DE TIJUCAS DO SUL"
  },
  {
    "code" : "88073291000199",
    "display" : "PREFEITURA MUNICIPAL DE BAGE"
  },
  {
    "code" : "01612492000139",
    "display" : "PREFEITURA MUNICIPAL DE CONEGO MARINHO MG"
  },
  {
    "code" : "46363933000144",
    "display" : "MUNICIPIO DE LOUVEIRA"
  },
  {
    "code" : "17847641000189",
    "display" : "MUNICIPIO DE BOTELHOS"
  },
  {
    "code" : "12330916000199",
    "display" : "PREFEITURA MUNICIPAL SAO JOSE DA LAJE"
  },
  {
    "code" : "83102681000126",
    "display" : "MUNICIPIO DE POUSO REDONDO"
  },
  {
    "code" : "00394544003443",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "08170862000255",
    "display" : "PREFEITURA MUNICIPAL DE PARNAMIRIM"
  },
  {
    "code" : "01612516000150",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAQUIM DE BICAS"
  },
  {
    "code" : "01749840000114",
    "display" : "SMS DE FRANCINOPOLIS"
  },
  {
    "code" : "12366720000154",
    "display" : "PREFEITURA MUNICIPAL DE PORTO CALVO"
  },
  {
    "code" : "27174051000196",
    "display" : "PREFEITURA MUNICIPAL DE MONTANHA"
  },
  {
    "code" : "31726490000131",
    "display" : "MUNICIPIO DE IBITIRAMA"
  },
  {
    "code" : "88254909000117",
    "display" : "UNIDADE BASICA DE SAUDE CENTRAL IVOTI"
  },
  {
    "code" : "00772500000141",
    "display" : "SMS DE SOCORRO DO PIAUI"
  },
  {
    "code" : "13827035000140",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MUTUIPE"
  },
  {
    "code" : "06115117000105",
    "display" : "PREFEITURA MUNICIPAL DE PARNARAMA"
  },
  {
    "code" : "02254640000153",
    "display" : "MUNICIPIO DE JUAZEIRO DO PIAUI SEC MUNICIPAL DE SAUDE E A"
  },
  {
    "code" : "78121936000168",
    "display" : "POLO DE ACADEMIA MODALIDADE AMPLIADA"
  },
  {
    "code" : "83102715000182",
    "display" : "MUNICIPIO DE RIO DO OESTE"
  },
  {
    "code" : "01629276000104",
    "display" : "PREFEITURA MUNICIPAL DE NOVO GAMA"
  },
  {
    "code" : "02320406000187",
    "display" : "PREFEITURA MUNICIPAL DE SAO LUIS DE MONTES BELOS GO"
  },
  {
    "code" : "02335258000174",
    "display" : "SECRETARIA MUNCIPAL DE SAUDE DE SANTO ANTONIO DE LISBOA"
  },
  {
    "code" : "63887848000102",
    "display" : "UNIDADE DE VIGILANCIA EM SAUDE"
  },
  {
    "code" : "44847663000111",
    "display" : "PREFEITURA MUNICIPAL DE SERRA NEGRA"
  },
  {
    "code" : "13922562000134",
    "display" : "CENTRO DE APOIO A SAUDE DA FAMILIA DE MUCUGE"
  },
  {
    "code" : "37465143000189",
    "display" : "MUNICIPIO DE ALTO BOA VISTA"
  },
  {
    "code" : "17954546000184",
    "display" : "EQUIPE DE SAUDE DA FAMILIA 04"
  },
  {
    "code" : "04194239000109",
    "display" : "PREFEITURA MUNICIPAL DE SANTA ISABEL DO RIO NEGRO"
  },
  {
    "code" : "06096391000176",
    "display" : "CORPO DE BOMBEIROS MILITAR DO ESTADO DE SANTA CATARINA"
  },
  {
    "code" : "14235899000136",
    "display" : "MUNICIPIO DE VALENCA"
  },
  {
    "code" : "44853331000140",
    "display" : "POSTO DE SAUDE DE ANHUMAS"
  },
  {
    "code" : "12263869000108",
    "display" : "PREFEITURA MUNICIPAL DE BARRA DE SAO MIGUEL"
  },
  {
    "code" : "10091528000177",
    "display" : "PREFEITURA MUNICIPAL DE BREJO DA MADRE DE DEUS"
  },
  {
    "code" : "08924003000123",
    "display" : "CEO TIPO I CARRAPATEIRA"
  },
  {
    "code" : "20101246000167",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DA REDE DE URGENCIA E EMER"
  },
  {
    "code" : "11040862000164",
    "display" : "PREFEITURA MUNICIPAL DE BODOCO"
  },
  {
    "code" : "88485412000100",
    "display" : "MUNICIPIO DE MATA"
  },
  {
    "code" : "18558098000162",
    "display" : "PREFEITURA MUNICIPAL DE DESCOBERTO"
  },
  {
    "code" : "44918712000160",
    "display" : "MUNICIPIO DE PANORAMA"
  },
  {
    "code" : "13621735000184",
    "display" : "MUNICIPIO DE IPECAETA"
  },
  {
    "code" : "01614606000180",
    "display" : "MUNICIPIO DE CAROEBE"
  },
  {
    "code" : "02296002000103",
    "display" : "HEITORAI PREF GABINETE DO PREFEITO"
  },
  {
    "code" : "18307405000132",
    "display" : "FARMACIA DE TODOS"
  },
  {
    "code" : "03442597000112",
    "display" : "PREFEITURA MUNICIPAL DE MARACAJU"
  },
  {
    "code" : "13100995000104",
    "display" : "PREFEITURA MUNICIPAL DE AREIA BRANCA"
  },
  {
    "code" : "76970375000146",
    "display" : "PREFEITURA MUNICIPAL DE SANTO INACIO"
  },
  {
    "code" : "45787652000156",
    "display" : "FARMACIA DE ALTO CUSTO"
  },
  {
    "code" : "24772113000173",
    "display" : "PREFEITURA MUNICIPAL DE RIBEIRAO CASCALHEIRA"
  },
  {
    "code" : "63025530000104",
    "display" : "UNIVERSIDADE DE SAO PAULO"
  },
  {
    "code" : "10640637000104",
    "display" : "SMS DE FLORIANO"
  },
  {
    "code" : "87896874000157",
    "display" : "VIGILANCIA EPIDEMIOLOGICA ALEGRETE"
  },
  {
    "code" : "45665890000199",
    "display" : "MUNICIPIO DE AVANHANDAVA"
  },
  {
    "code" : "44498467000189",
    "display" : "PREFEITURA MUNICIPAL DE IGARACU DO TIETE"
  },
  {
    "code" : "13701966000106",
    "display" : "MUNICIPIO DE ITAGIBA"
  },
  {
    "code" : "28812972000108",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE BOM JESUS DO ITABAPOANA"
  },
  {
    "code" : "08142655000106",
    "display" : "MUNICIPIO DE BOA SAUDE"
  },
  {
    "code" : "11040912000103",
    "display" : "MUNICIPIO DE TRINDADE"
  },
  {
    "code" : "08144800000198",
    "display" : "MUNICIPIO DE SANTO ANTONIO"
  },
  {
    "code" : "14006977000120",
    "display" : "MUNICIPIO DE CRUZ DAS ALMAS"
  },
  {
    "code" : "08741688000172",
    "display" : "MUNICIPIO DE POCINHOS"
  },
  {
    "code" : "84722933000182",
    "display" : "MUNICIPIO DE TEIXEIROPOLIS"
  },
  {
    "code" : "13844071000112",
    "display" : "PREFEITURA MUNICIPAL DE LAMARAO"
  },
  {
    "code" : "87613535000116",
    "display" : "MUNICIPIO DE CARAZINHO"
  },
  {
    "code" : "82940776000156",
    "display" : "CENTRAL DE REGULACAO DO ACESSO"
  },
  {
    "code" : "09069709000118",
    "display" : "PREFEITURA MUNICIPAL DE SAO BENTO"
  },
  {
    "code" : "01612327000187",
    "display" : "PREFEITURA MUNICIPAL DE MARANHAOZINHO"
  },
  {
    "code" : "34306340000167",
    "display" : "FUNDACAO DE HEMATOLOGIA E HEMOTERAPIA DA BAHIA"
  },
  {
    "code" : "01612626000111",
    "display" : "SECRETARIA UNICIPAL DE SAUDE"
  },
  {
    "code" : "03330453000174",
    "display" : "MUNICIPIO DE LADARIO"
  },
  {
    "code" : "46605051000148",
    "display" : "MUNICIPIO DE APARECIDA DOESTE"
  },
  {
    "code" : "18279075000119",
    "display" : "PREFEITURA MUNCIPAL DE SANTA FE DE MINAS"
  },
  {
    "code" : "01612393000157",
    "display" : "PREFEITURA MUNICIPAL DE RIO DO FOGO"
  },
  {
    "code" : "16418766000120",
    "display" : "MUNICIPIO DE CARAIBAS"
  },
  {
    "code" : "18025916000161",
    "display" : "MUNICIPIO DE CONSOLACAO"
  },
  {
    "code" : "18017467000100",
    "display" : "PREFEITURA MUNICIPAL DE VARZELANDIA"
  },
  {
    "code" : "76161181000108",
    "display" : "MUNICIPIO DE PALMAS PR"
  },
  {
    "code" : "01614087000150",
    "display" : "MUNICIPIO DE BREJO ALEGRE"
  },
  {
    "code" : "80874100000186",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE BOM SUCESSO DO SUL"
  },
  {
    "code" : "10140978000102",
    "display" : "MUNICIPIO DE JUPI"
  },
  {
    "code" : "13695028000132",
    "display" : "MUNICIPIO DE CONCEICAO DO ALMEIDA"
  },
  {
    "code" : "45126851000113",
    "display" : "CAPS I ELISIARIO ITAJOBI MARAPOAMA"
  },
  {
    "code" : "04530390000162",
    "display" : "PREFEITURA MUNICIPAL DE TAPAUA"
  },
  {
    "code" : "83102350000196",
    "display" : "MUNICIPIO DE BOTUVERA"
  },
  {
    "code" : "18241364000129",
    "display" : "PREFEITURA MUNICIPAL DE SAO TOMAS DE AQUINO"
  },
  {
    "code" : "01611836000195",
    "display" : "PREFEITURA MUNICIPAL DE SAO RAIMUNDO DO DOCA BEZERRA"
  },
  {
    "code" : "06222616000193",
    "display" : "MUNICIPIO DE HUMBERTO DE CAMPOS"
  },
  {
    "code" : "01613194000163",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ANAPU"
  },
  {
    "code" : "01614374000160",
    "display" : "CENTRAL DE REGULACAO MUNICIPAL DE ALTO BELA VISTA"
  },
  {
    "code" : "00394544004849",
    "display" : "POSTO DE SAUDE ALDEIA IRINAPAIN"
  },
  {
    "code" : "28539872000141",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO CANARIO"
  },
  {
    "code" : "88568902000170",
    "display" : "MUNICIPIO DE SAO JOSE DO NORTE"
  },
  {
    "code" : "24616187000110",
    "display" : "MUNICIPIO DE DOIS IRMAOS DO BURITI"
  },
  {
    "code" : "17724576000102",
    "display" : "MUNICIPIO DE SENADOR CORTES"
  },
  {
    "code" : "45685872000179",
    "display" : "PREFEITURA MUNICIPAL DE REGISTRO"
  },
  {
    "code" : "83334698000109",
    "display" : "PREFEITURA MUNICIPAL DE SANTA BARBARA DO PARA"
  },
  {
    "code" : "01751604000132",
    "display" : "SMS DE SIMPLICIO MENDES"
  },
  {
    "code" : "11367414000170",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CARNAIBA"
  },
  {
    "code" : "01612544000177",
    "display" : "MUNICIPIO DE CONCEICAO DO LAGO ACU"
  },
  {
    "code" : "45190824000100",
    "display" : "PREFEITURA DE JAMBEIRO"
  },
  {
    "code" : "34925131000100",
    "display" : "PREFEITURA MUNICIPAL DE PEDRA BRANCA DO AMAPARI"
  },
  {
    "code" : "01612508000103",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MARIO CAMPOS"
  },
  {
    "code" : "88363189000128",
    "display" : "PREFEITURA MUNICIPAL DE TRIUNFO"
  },
  {
    "code" : "67360404000167",
    "display" : "MUNICIPIO DE CAMPINA DO MONTE ALEGRE"
  },
  {
    "code" : "03238672000128",
    "display" : "MUNICIPIO DE PORTO ALEGRE DO NORTE"
  },
  {
    "code" : "18625129000150",
    "display" : "MUNICIPIO DE CALDAS"
  },
  {
    "code" : "54724802000173",
    "display" : "MUNICIPIO DE BOREBI"
  },
  {
    "code" : "18715433000199",
    "display" : "PREFEITURA MUNICIPAL DE MATEUS LEME"
  },
  {
    "code" : "45511847000179",
    "display" : "PREFEITURA MUNICIPAL DE ARACATUBA"
  },
  {
    "code" : "75388850000108",
    "display" : "UNIDADE BASICA DE SAUDE CLEUZA RODRIGUES DOS SANTOS"
  },
  {
    "code" : "86051398000100",
    "display" : "PREFEITURA MUNICIPAL DE SAO BENTO DO SUL"
  },
  {
    "code" : "01658614000128",
    "display" : "SMS DE PAES LANDIM"
  },
  {
    "code" : "10273548000169",
    "display" : "MUNICIPIO DE CORTES"
  },
  {
    "code" : "45550167000164",
    "display" : "PREFEITURA DE IGUAPE"
  },
  {
    "code" : "17747924000159",
    "display" : "MUNICIPIO DE SANTOS DUMONT"
  },
  {
    "code" : "75963256000101",
    "display" : "UNIDADE DE SAUDE RIO AZUL"
  },
  {
    "code" : "12367892000142",
    "display" : "PREFEITURA MUNICIPAL DE CANAPI"
  },
  {
    "code" : "01612682000156",
    "display" : "MUNICIPIO DE CANTA"
  },
  {
    "code" : "01601656000122",
    "display" : "MUNICIPIO DE TOCOS DO MOJI"
  },
  {
    "code" : "07536444000195",
    "display" : "MUNICIPIO DE NOVA OLINDA"
  },
  {
    "code" : "76968627000100",
    "display" : "DEPARTAMENTO DE VIGILANCIA EM SAUDE"
  },
  {
    "code" : "36403954000192",
    "display" : "MUNICIPIO DE IRUPI"
  },
  {
    "code" : "11034741000100",
    "display" : "PREFEITURA MUNICIPAL DE CALCADO"
  },
  {
    "code" : "03507563000169",
    "display" : "PREFEITURA MUNICIPAL DE BARAO DE MELGACO"
  },
  {
    "code" : "01612632000179",
    "display" : "PREFEITURA MUNICIPAL DE SANTA FILOMENA DO MARANHAO"
  },
  {
    "code" : "21461546000110",
    "display" : "PREFEITURA MUNICIPAL DE JANUARIA"
  },
  {
    "code" : "11049814000137",
    "display" : "PREFEITURA MUNICIPAL DE GLORIA DO GOITA"
  },
  {
    "code" : "18296632000100",
    "display" : "MUNICIPIO DE ABAETE"
  },
  {
    "code" : "11358165000156",
    "display" : "MUNICIPIO DE CUSTODIA"
  },
  {
    "code" : "35050756000120",
    "display" : "PREFEITURA MUNICIPAL DE FORTIM"
  },
  {
    "code" : "00877406000157",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE UNIAO DA MATA"
  },
  {
    "code" : "76331941000170",
    "display" : "MUNICIPIO DE CORNELIO PROCOPIO"
  },
  {
    "code" : "13626205000129",
    "display" : "MUNICIPIO DE IRARA"
  },
  {
    "code" : "76282714000100",
    "display" : "PREFEITURA MUNICIPAL DE DOUTOR CAMARGO"
  },
  {
    "code" : "92410463000140",
    "display" : "SAO JOSE DAS MISSOES"
  },
  {
    "code" : "18312132000114",
    "display" : "RAPOSOS CENTRO MUNICIPAL DE IMUNIZACAO"
  },
  {
    "code" : "75741363000187",
    "display" : "MJNICIPIO DE JARDIM ALEGRE"
  },
  {
    "code" : "01696901000122",
    "display" : "MUNICIPIO DE SAO JOSE DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "66229105000125",
    "display" : "MUNICIPIO DE CAPITAO ANDRADE"
  },
  {
    "code" : "76217025000103",
    "display" : "MUNICIPIO DE MOREIRA SALES"
  },
  {
    "code" : "04077251000125",
    "display" : "PREFEITURA MUNICIPAL DE SENADOR GUIOMARD"
  },
  {
    "code" : "34671016000148",
    "display" : "CAF CENTRAL DE A FARMACEUTICO DE PAU DARCO"
  },
  {
    "code" : "45115391000128",
    "display" : "MUNICIPIO DE GUARANI DOESTE"
  },
  {
    "code" : "01612360000107",
    "display" : "PREFEITURA MUNICIPAL DE CACHOEIRA EDO PIRIA"
  },
  {
    "code" : "46177523000109",
    "display" : "MUNICIPIO DE SAO VICENTE"
  },
  {
    "code" : "87612537000190",
    "display" : "MUNICIPIO DE PASSO FUNDO"
  },
  {
    "code" : "01612757000107",
    "display" : "MUNICIPIO DE COXIXOLA"
  },
  {
    "code" : "18125138000182",
    "display" : "PREF MUN DE BONFINOPOLIS DE MINAS"
  },
  {
    "code" : "36985463000105",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE COCALZINHO DE GOIAS"
  },
  {
    "code" : "08449571000110",
    "display" : "MUNICIPIO DE SENADOR ELOI DE SOUZA"
  },
  {
    "code" : "25004771000188",
    "display" : "PREFEITURA MUNICIPAL DE TROMBAS"
  },
  {
    "code" : "45323474000102",
    "display" : "MUNICIPIO DE ARAMINA"
  },
  {
    "code" : "83028415000109",
    "display" : "LABORATORIO MUNICIPAL"
  },
  {
    "code" : "25223850000180",
    "display" : "PREFEITURA MUNICIPAL DE URUCUIA"
  },
  {
    "code" : "18302307000102",
    "display" : "PREFEITURA MUNICIPAL DE NOVA UNIAO"
  },
  {
    "code" : "82821182000126",
    "display" : "LABORATORIO MUNICIPAL"
  },
  {
    "code" : "04214419000105",
    "display" : "PREFEITURA MUNICIPAL DE LUIS EDUARDO MAGALHAES"
  },
  {
    "code" : "01612593000100",
    "display" : "PM DO MORRO CHAPEU DO PIAUI"
  },
  {
    "code" : "18029165000151",
    "display" : "MUNICIPIO DE LIBERDADE"
  },
  {
    "code" : "46199253000137",
    "display" : "MUNICIPIO DE MINEIROS DO TIETE"
  },
  {
    "code" : "44567014000167",
    "display" : "MUNICIPIO DE SAO PEDRO DO TURVO"
  },
  {
    "code" : "08889826000165",
    "display" : "MUNICIPIO DE PEDRA BRANCA"
  },
  {
    "code" : "18244376000107",
    "display" : "MUNICIPIO DE LAVRAS"
  },
  {
    "code" : "01825794000195",
    "display" : "SMS DE JARDIM DO MULATO"
  },
  {
    "code" : "09151796000158",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA"
  },
  {
    "code" : "11097359000145",
    "display" : "PREFEITURA MUNICIPAL DE JOAO ALFREDO"
  },
  {
    "code" : "91618439000138",
    "display" : "SAMU 2 NOVA PRATA"
  },
  {
    "code" : "01291707000167",
    "display" : "PREFEITURA MUNICIPAL DE GOIANIRA"
  },
  {
    "code" : "46578506000183",
    "display" : "PREFEITURA DA ESTANCIA BALNEARIA DE MONGAGUA"
  },
  {
    "code" : "87893111000152",
    "display" : "MUNICIPIO DE SAO LOURENCO DO SUL"
  },
  {
    "code" : "01613321000124",
    "display" : "MUNICIPIO DE CANAA DOS CARAJAS"
  },
  {
    "code" : "12332987000120",
    "display" : "MUNICIPIO DE COLONIA LEOPOLDINA"
  },
  {
    "code" : "87613592000103",
    "display" : "MUNICIPIO DE IBIACA"
  },
  {
    "code" : "07566920000110",
    "display" : "MUNICIPIO DE MORRINHOS"
  },
  {
    "code" : "13751276000153",
    "display" : "MUNICIPIO DE ITARANTIM"
  },
  {
    "code" : "50387844000105",
    "display" : "PREFEITURA MUNICIPAL DE JABOTICABAL"
  },
  {
    "code" : "01612348000100",
    "display" : "MUNICIPIO DE SAO ROBERTO"
  },
  {
    "code" : "01617905000178",
    "display" : "MUNICIPIO DE CARLINDA"
  },
  {
    "code" : "10106250000164",
    "display" : "MUNICIPIO TUPANATINGA"
  },
  {
    "code" : "08993909000523",
    "display" : "PREFEITURA MUNICIPAL DE ESPERANCA"
  },
  {
    "code" : "06377063000148",
    "display" : "MUNICIPIO DE GRAJAU"
  },
  {
    "code" : "06138366000108",
    "display" : "MUNICIPIO DE PRESIDENTE DUTRA"
  },
  {
    "code" : "08739138000119",
    "display" : "MUNICIPIO DE MASSARANDUBA"
  },
  {
    "code" : "09012493000154",
    "display" : "PREFEITURA MUNICIPAL DE CABEDELO"
  },
  {
    "code" : "18178400000157",
    "display" : "PREFEITURA MUNICIPAL DE CAMPESTRE"
  },
  {
    "code" : "22855167000177",
    "display" : "PREFEITURA MUNICIPAL"
  },
  {
    "code" : "07827165000180",
    "display" : "PREF M GRANJA"
  },
  {
    "code" : "13857123000195",
    "display" : "FUNDO MUNICIPAL DE SAUDE CANDIDO SALES"
  },
  {
    "code" : "14105191000160",
    "display" : "MUNICIPIO DE RIACHO DE SANTANA"
  },
  {
    "code" : "01318898000103",
    "display" : "MUNICIPIO DE ARACU"
  },
  {
    "code" : "00078790000128",
    "display" : "MUNICIPIO DE DOVERLANDIA"
  },
  {
    "code" : "03439239000150",
    "display" : "PREFEITURA MUNICIPAL DE BARRA DO GARCAS"
  },
  {
    "code" : "88000922000140",
    "display" : "FARMACIA BASICA MUNICIPAL MOSTARDAS"
  },
  {
    "code" : "16298929000189",
    "display" : "PREFEITURA MUNICIPAL DE ADUSTINA"
  },
  {
    "code" : "10349041000141",
    "display" : "PREFEITURA MUNICIPAL DE TABIRA"
  },
  {
    "code" : "12243697000100",
    "display" : "ACADEMIA DA SAUDE ROSETE ANDRADE"
  },
  {
    "code" : "76950062000126",
    "display" : "MUNICIPIO DE BARBOSA FERRAZ"
  },
  {
    "code" : "76105667000110",
    "display" : "MUNICIPIO DE AGUDOS DO SUL"
  },
  {
    "code" : "01395458000150",
    "display" : "PREFEITURA MUNICIPAL DE ITAGUATINS"
  },
  {
    "code" : "45290418000119",
    "display" : "VISA VIGILANCIA EM SAUDE SANITARIA E EPIDEMIOLOGICA"
  },
  {
    "code" : "18675918000104",
    "display" : "MUNICIPIO DE ESTIVA"
  },
  {
    "code" : "01094665000174",
    "display" : "MACOS JOSE DOS SANTOS"
  },
  {
    "code" : "80989965000198",
    "display" : "MUNICIPIO DE SANTA ROSA DO SUL"
  },
  {
    "code" : "18279059000126",
    "display" : "PREFEITURA MUNICIPAL DE VARZEA DA PALMA"
  },
  {
    "code" : "08349102000129",
    "display" : "MUNICIPIO DE CARAUBAS"
  },
  {
    "code" : "13761697000165",
    "display" : "MUNICIPIO DE ITAMARAJU"
  },
  {
    "code" : "01612831000187",
    "display" : "MUNICIPIO DE MATOES DO NORTE"
  },
  {
    "code" : "01615784000125",
    "display" : "MUNICIPIO DE POCO DE JOSE DE MOURA"
  },
  {
    "code" : "16137309000168",
    "display" : "MUNICIPIO DE UBAITABA"
  },
  {
    "code" : "01298975000100",
    "display" : "PREFEITURA MUNICIPAL DE ALEXANIA"
  },
  {
    "code" : "13719646000175",
    "display" : "MUNICIPIO DE ITABERABA"
  },
  {
    "code" : "75801738000157",
    "display" : "PREFEITURA DO MUNICIPIO DE TAPIRA"
  },
  {
    "code" : "08348989000130",
    "display" : "MUNICIPIO DE ANTONIO MARTINS"
  },
  {
    "code" : "13692033000191",
    "display" : "MUNICIPIO DE PILAO ARCADO"
  },
  {
    "code" : "09164716000794",
    "display" : "MUNICIPIO DE BREJO DOS SANTOS"
  },
  {
    "code" : "35450790000191",
    "display" : "PREFEITURA MUNICIPAL DE JUCATI"
  },
  {
    "code" : "82777251000141",
    "display" : "MUNICIPIO TREZE TILIAS"
  },
  {
    "code" : "46737219000179",
    "display" : "PREFEITURA MUNICIPAL DE BORBOREMA"
  },
  {
    "code" : "05105283000150",
    "display" : "MUNICIPIO DE CAMETA"
  },
  {
    "code" : "00114801000188",
    "display" : "PREFEITURA MUNICIPAL DE FATIMA"
  },
  {
    "code" : "09090689000167",
    "display" : "MUNICIPIO DE SANTA LUZIA"
  },
  {
    "code" : "76910900000138",
    "display" : "LABORATORIO MUNICIPAL DE ANALISES CLINICAS DE JAGUARIAIVA"
  },
  {
    "code" : "78485554000113",
    "display" : "CENTRAL DE REGULACAO DO ACESSO"
  },
  {
    "code" : "00003848000174",
    "display" : "PREFEITURA MUNICIPAL DE FIGUEIROPOLIS"
  },
  {
    "code" : "08922718000147",
    "display" : "MUNICIPIO DE SAO MAMEDE"
  },
  {
    "code" : "10091585000156",
    "display" : "MUNICIPIO DE SAO CAITANO"
  },
  {
    "code" : "18363929000140",
    "display" : "MUNICIPIO DE BRUMADINHO"
  },
  {
    "code" : "01135227000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "18836957000138",
    "display" : "PROGRAMA DE SAUDE DA FAMILIA BAIRRO CEU AZUL"
  },
  {
    "code" : "01612495000172",
    "display" : "PREFEITURA MUNICIPAL DE NINHEIRA"
  },
  {
    "code" : "78505591000146",
    "display" : "MUNICIPIO DE UNIAO DO OESTE"
  },
  {
    "code" : "14126692000123",
    "display" : "MUNICIPIO DE CONDE"
  },
  {
    "code" : "15884109000106",
    "display" : "MUNICIPIO DE NOVA BRASILANDIA DO OESTE"
  },
  {
    "code" : "08349037000131",
    "display" : "MUNICIPIO DE RAFAEL GODEIRO"
  },
  {
    "code" : "18493239000106",
    "display" : "MUNICIPIO DE ITANHOMI"
  },
  {
    "code" : "02056752000108",
    "display" : "PREFEITURA MUNICIPAL DE MAURILANDIA"
  },
  {
    "code" : "17005653000166",
    "display" : "MUNICIPIO DE BELO ORIENTE"
  },
  {
    "code" : "18409219000104",
    "display" : "MUNICIPIO DE SANTA MARIA DO SUACUI"
  },
  {
    "code" : "17754177000186",
    "display" : "ESTRATEGIA DE SAUDE DA FAMILIA PREFEITO GERALDO ALVES"
  },
  {
    "code" : "10091494000110",
    "display" : "MUNICIPIO DE AGRESTINA"
  },
  {
    "code" : "06554752000180",
    "display" : "SMS DE SAUDE DE ANGICAL DO PIAUI"
  },
  {
    "code" : "83102707000136",
    "display" : "MUNICIPIO DE RIO DO CAMPO"
  },
  {
    "code" : "05149141000194",
    "display" : "PREFEITURA MUNICIPAL DE PRIMAVERA"
  },
  {
    "code" : "11097300000157",
    "display" : "PREFEITURA MUNICIPAL DE PASSIRA"
  },
  {
    "code" : "83102475000116",
    "display" : "CENTRAL DE MEDICAMENTOS"
  },
  {
    "code" : "05854534000107",
    "display" : "MUNICIPIO DE SAO JOAO DO ARAGUAIA"
  },
  {
    "code" : "12459616000104",
    "display" : "MUNICIPIO DE OCARA"
  },
  {
    "code" : "08094708000160",
    "display" : "MUNICIPIO DE IPUEIRA"
  },
  {
    "code" : "66230384000147",
    "display" : "PREFEITURA MUNICIPAL DE JAMPRUCA"
  },
  {
    "code" : "76170240000104",
    "display" : "MUNICIPIO DE TELEMACO BORBA"
  },
  {
    "code" : "44544690000115",
    "display" : "PREFEITURA MUNICIPAL DE TAIACU SP"
  },
  {
    "code" : "34621748000123",
    "display" : "UNIVERSIDADE DO PARA"
  },
  {
    "code" : "05489935000105",
    "display" : "MUNICIPIO DE MORROS"
  },
  {
    "code" : "23066905000160",
    "display" : "PREFEITURA MUNICIPAL DE LARANJAL DO JARI"
  },
  {
    "code" : "46578522000176",
    "display" : "PREFEITURA MUNICIPAL DE ITARIRI"
  },
  {
    "code" : "08349086000174",
    "display" : "MUNICIPIO DE FELIPE GUERRA"
  },
  {
    "code" : "87612867000186",
    "display" : "MUNICIPIO DE BOA VISTA DO BURICA"
  },
  {
    "code" : "17005000000187",
    "display" : "MUNICIPIO DE GALILEIA"
  },
  {
    "code" : "07847379000119",
    "display" : "MUNICIPIO DE ACOPIARA"
  },
  {
    "code" : "16416521000164",
    "display" : "MUNICIPIO DE MIRANTE"
  },
  {
    "code" : "06553945000117",
    "display" : "MUNICIPIO DE SANTO INACIO DO PIAUI"
  },
  {
    "code" : "29111093000103",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E PROMOCAO SOCIAL"
  },
  {
    "code" : "44529592000109",
    "display" : "PREFEITURA MUNICIPAL DE GUAIMBE"
  },
  {
    "code" : "13635008000176",
    "display" : "MUNICIPIO DE SANTA CRUZ CABRALIA"
  },
  {
    "code" : "28168515000114",
    "display" : "CONSORCIO INTERM MULTIFINALITARIO DO VALE DO JEQUI E REGIAO"
  },
  {
    "code" : "13796461000164",
    "display" : "MUNICIPIO DE MUNIZ FERREIRA"
  },
  {
    "code" : "01131010000129",
    "display" : "MUNICIPIO DE OUVIDOR"
  },
  {
    "code" : "16971376000183",
    "display" : "PREFEITURA MUNICIPAL DE ATALEIA"
  },
  {
    "code" : "22981088000102",
    "display" : "MUNICIPIO DE TUCUMA"
  },
  {
    "code" : "14210512000197",
    "display" : "MUNICIPIO DE ITANHEM"
  },
  {
    "code" : "75740829000120",
    "display" : "PREFEITURA MUNICIPAL DE BORRAZOPOLIS"
  },
  {
    "code" : "08943227000182",
    "display" : "ACADEMIA DA SAUDE DE CONCEICAO PB"
  },
  {
    "code" : "03184066000177",
    "display" : "MUNICIPIO DE AGUA CLARA"
  },
  {
    "code" : "87613154000137",
    "display" : "PREF MUN CORONEL BICACO"
  },
  {
    "code" : "93244606000153",
    "display" : "PREFEITURA MUNICIPAL DE INHACORA"
  },
  {
    "code" : "08294688000171",
    "display" : "PREFEITURA MUNICIPAL DE AFONSO BEZERRA"
  },
  {
    "code" : "25064064000187",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "03424272000107",
    "display" : "MUNICIPIO DE NOBRES"
  },
  {
    "code" : "18715391000196",
    "display" : "MUNICIPIO DE BETIM"
  },
  {
    "code" : "11097243000106",
    "display" : "PREFEITURA MUNICIPAL DE FEIRA NOVA"
  },
  {
    "code" : "08146680000168",
    "display" : "PREFEITURA MUNICIPAL DE SERRA DE SAO BENTO"
  },
  {
    "code" : "13880257000127",
    "display" : "MUNICIPIO DE XIQUE XIQUE"
  },
  {
    "code" : "03342920000186",
    "display" : "DEPARTAMENTO FARMACEUTICO DE CASSILANDIA"
  },
  {
    "code" : "16449902000140",
    "display" : "MUNICIPIO DE UMBURANAS"
  },
  {
    "code" : "83102806000118",
    "display" : "MUNICIPIO DE RIO DOS CEDROS"
  },
  {
    "code" : "83102772000161",
    "display" : "MUNICIPIO DE ASCURRA"
  },
  {
    "code" : "83102582000144",
    "display" : "MUNICIPIO DE AGROLANDIA"
  },
  {
    "code" : "04262432000121",
    "display" : "PREFEITURA MUNICIPAL DE COARI"
  },
  {
    "code" : "10294254000113",
    "display" : "PREFEITURA MUNICIPAL DE OROBO"
  },
  {
    "code" : "94577574000170",
    "display" : "MUNICIPIO DE VALE DO SOL"
  },
  {
    "code" : "46596151000155",
    "display" : "MUNICIPIO DA ESTANCIA TURISTICA DE OLIMPIA"
  },
  {
    "code" : "08928517000157",
    "display" : "MUNICIPIO DE BELEM"
  },
  {
    "code" : "15023955000131",
    "display" : "PREFEITURA MUNICIPAL DE JUSCIMEIRA"
  },
  {
    "code" : "18307488000160",
    "display" : "ACADEMIA DA SAUDE NALVIOSAN GONCALVES GLORIA"
  },
  {
    "code" : "02391407000112",
    "display" : "PREFEITURA MUNICIPAL DE ARAGUACU"
  },
  {
    "code" : "82926585000130",
    "display" : "MUNICIPIO DE RIO FORTUNA"
  },
  {
    "code" : "92406115000107",
    "display" : "UNIDADE BASICA DE SAUDE 2"
  },
  {
    "code" : "45331188000199",
    "display" : "PREFEITURA MUNICIPAL DE CONCHAL"
  },
  {
    "code" : "48344014000159",
    "display" : "PREFEITURA DO MUNICIPIO DE GUAIRA"
  },
  {
    "code" : "45279643000154",
    "display" : "PREFEITURA MUNICIPAL DE NAZARE PAULISTA"
  },
  {
    "code" : "63761902000160",
    "display" : "PREFEITURA MUNICIPAL DE CANDEIAS DO JAMARI"
  },
  {
    "code" : "05196548000172",
    "display" : "PREFEITURA MUNICIPAL DE ACARA"
  },
  {
    "code" : "05058458000115",
    "display" : "MUNICIPIO DE BARCARENA"
  },
  {
    "code" : "00394544004415",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA TAPAJOS"
  },
  {
    "code" : "05149133000148",
    "display" : "PREFEITURA MUNICIPAL DE OUREM"
  },
  {
    "code" : "01067966000109",
    "display" : "PREFEITURA MUNICIPAL DE PONTE ALTA DO BOM JESUS"
  },
  {
    "code" : "05303565000161",
    "display" : "PREFEITURA MUNICIPAL DE NOVA IORQUE"
  },
  {
    "code" : "06232615000120",
    "display" : "PREFEITURA MUNICIPAL DE SANTA QUITERIA DO MARANHAO"
  },
  {
    "code" : "01597629000123",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO PARAISO"
  },
  {
    "code" : "01098929000168",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DAS VERTENTES"
  },
  {
    "code" : "18128207000101",
    "display" : "PREFEITURA MUNICIPAL DE UBA FMS"
  },
  {
    "code" : "18017459000163",
    "display" : "MUNICIPIO DE UBAI"
  },
  {
    "code" : "27165703000126",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE KENNEDY"
  },
  {
    "code" : "01614414000173",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SAO JOSE DE UBA"
  },
  {
    "code" : "44215846000114",
    "display" : "MUNICIPIO DE ARARAS"
  },
  {
    "code" : "53307906000110",
    "display" : "PREFEITURA MUNICIPAL DE CAIUA"
  },
  {
    "code" : "45732013000193",
    "display" : "MUNICIPIO DE CHARQUEADA"
  },
  {
    "code" : "45368016000190",
    "display" : "PREFEITURA MUNICIPAL DE LUIZ ANTONIO"
  },
  {
    "code" : "46476131000140",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE VENCESLAU"
  },
  {
    "code" : "45787678000102",
    "display" : "PREFEITURA MUNICIPAL DE VALINHOS"
  },
  {
    "code" : "76105634000170",
    "display" : "PREFEITURA MUNICIPAL DE COLOMBO"
  },
  {
    "code" : "87613196000178",
    "display" : "SAMU 192 MOTOLANCIA SEBERI"
  },
  {
    "code" : "37465002000166",
    "display" : "PREFEITURA MUNICIPAL DE QUERENCIA"
  },
  {
    "code" : "01612691000147",
    "display" : "MUNICIPIO DE SAO DOMINGOS"
  },
  {
    "code" : "02440894000166",
    "display" : "PREFEITURA MUNICIPAL DE MULUNGU"
  },
  {
    "code" : "08700684000146",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ALAGOA NOVA"
  },
  {
    "code" : "08923997000163",
    "display" : "CENTRO DE ESPECIALIDADES ODONTOLOGICAS CACHOEIRA DOS INDIOS"
  },
  {
    "code" : "11040904000167",
    "display" : "PREFEITURA MUNICIPAL DE OURICURI"
  },
  {
    "code" : "13673314000105",
    "display" : "MUNICIPIO DE DOM BASILIO"
  },
  {
    "code" : "13634985000159",
    "display" : "MUNICIPIO DE GUARATINGA"
  },
  {
    "code" : "17879859000115",
    "display" : "UNIFERSIDADE FEDERAL DE ALFENAS UNIFAL MG"
  },
  {
    "code" : "21186804000105",
    "display" : "NUCLEO DE TELESSAUDE UFSJ CCO"
  },
  {
    "code" : "73357469000156",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA SANTA"
  },
  {
    "code" : "10183929000157",
    "display" : "PREFEITURA MUNICIPAL DE AGUA PRETA"
  },
  {
    "code" : "18301069000110",
    "display" : "PREFEITURA MUNICIPAL DE SERRA DA SAUDADE"
  },
  {
    "code" : "01613123000160",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO DO ANTA"
  },
  {
    "code" : "24380651000112",
    "display" : "PREFEITURA MUNICIPAL DE SAO GONCALO DO RIO ABAIXO"
  },
  {
    "code" : "18404913000139",
    "display" : "PREFEITURA MUNICIPAL DE FREI GASPAR"
  },
  {
    "code" : "18188268000164",
    "display" : "PREFEITURA MUNICIPAL DE DOM VICOSO"
  },
  {
    "code" : "24791154000107",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO PARAISO"
  },
  {
    "code" : "01607539000176",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO MAGRO"
  },
  {
    "code" : "75393082000180",
    "display" : "PREFEITURA MUNICIPAL DE SERTANEJA"
  },
  {
    "code" : "82892308000153",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BIGUACU"
  },
  {
    "code" : "90898487000164",
    "display" : "PREFEITURA MUNICIPAL DE COTIPORA"
  },
  {
    "code" : "01612331000145",
    "display" : "PREFEITURA MUNICIPAL DE BOA VISTA DO GURUPI"
  },
  {
    "code" : "10192854000170",
    "display" : "LABORATORIO REGIONAL DE PROTESE DENTARIA"
  },
  {
    "code" : "76416866000140",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "31723570000133",
    "display" : "MUNICIPIO DE VARGEM ALTA"
  },
  {
    "code" : "01612479000180",
    "display" : "MUNICIPIO DE PAI PEDRO"
  },
  {
    "code" : "01613075000100",
    "display" : "MUNICIPIO DE SAO GERALDO DO BAIXIO"
  },
  {
    "code" : "03239019000183",
    "display" : "MUNICIPIO DE GUARANTA DO NORTE"
  },
  {
    "code" : "01067925000112",
    "display" : "MUNICIPIO DE NOVA ROMA"
  },
  {
    "code" : "02070571000128",
    "display" : "PREFEITURA MUNICIPAL DE LIZARDA"
  },
  {
    "code" : "18245175000124",
    "display" : "UNIDADE BASICA DE SAUDE ALFREDO PEREIRA"
  },
  {
    "code" : "01612671000176",
    "display" : "MUNICIPIO DE SANTO AMARO DO MARANHAO"
  },
  {
    "code" : "02056745000106",
    "display" : "PREFEITURA MUNICIPAL DE PARANAIGUARA"
  },
  {
    "code" : "02682675000193",
    "display" : "SMS E MEIO AMBIENTE ELESBAO VELOSO"
  },
  {
    "code" : "01598550000117",
    "display" : "PREFEITURA MUNICIPAL DE CAMPESTRE DO MARANHAO"
  },
  {
    "code" : "07680846000169",
    "display" : "MUNICIPIO DE IPUEIRAS"
  },
  {
    "code" : "09072463000133",
    "display" : "MUNICIPIO DE SALGADO DE SAO FELIX"
  },
  {
    "code" : "07438591000122",
    "display" : "PREFEITURA MUNICIPAL DE GENERAL SAMPAIO"
  },
  {
    "code" : "14200406000122",
    "display" : "MUNICIPIO DE ITAGI"
  },
  {
    "code" : "07403769000108",
    "display" : "NASF ITAICABA"
  },
  {
    "code" : "83021147000195",
    "display" : "MUNICIPIO DE CUNHA PORA"
  },
  {
    "code" : "01578554000133",
    "display" : "PREFEITURA MUNICIPAL DE GOVERNADOR LUIZ ROCHA"
  },
  {
    "code" : "01555070000179",
    "display" : "PREFEITURA MUNICIAPAL DE MARAJA DO SENA"
  },
  {
    "code" : "08085318000124",
    "display" : "MUNICIPIO DE IPANGUACU"
  },
  {
    "code" : "04191078000191",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01367762000193",
    "display" : "MUNICIPIO DE FIGUEIROPOLIS DOESTE"
  },
  {
    "code" : "02070712000102",
    "display" : "VIGILANCIA EM SAUDE DE TOCANTINIA"
  },
  {
    "code" : "03567930000110",
    "display" : "MUNICIPIO DE ANTONIO JOAO"
  },
  {
    "code" : "15023906000107",
    "display" : "LABORATORIO MUNICIPAL DE AGUA DE REFERENCIA REGIONAL AF"
  },
  {
    "code" : "13134614000108",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO DO BRITO"
  },
  {
    "code" : "95952248000169",
    "display" : "PREFEITURA MUNICIPAL DE MIRIM DOCE"
  },
  {
    "code" : "13880703000101",
    "display" : "PREFEITURA MUNICIPAL DE BARRA"
  },
  {
    "code" : "01617413000182",
    "display" : "HOSPITAL MUNICIPAL DR CELSO MAEDA"
  },
  {
    "code" : "46634226000145",
    "display" : "PREFEITURA MUNICIPAL DE AGUAS DE SANTA BARBARA"
  },
  {
    "code" : "18667212000192",
    "display" : "MUNICIPIO DE POUSO ALTO"
  },
  {
    "code" : "07589369000120",
    "display" : "PREFEITURA MUNICIPAL DE CASCAVEL"
  },
  {
    "code" : "04034526000143",
    "display" : "SECRETARIA DE ESTADO DE SAUDE"
  },
  {
    "code" : "46313714000150",
    "display" : "PREFEITURA MUNICIPAL DE ITIRAPINA"
  },
  {
    "code" : "01734317000114",
    "display" : "SMS DE SAO MIGUEL DO TAPUIO"
  },
  {
    "code" : "09048976000109",
    "display" : "MUNICIPIO DE REMIGIO"
  },
  {
    "code" : "94702784000143",
    "display" : "PREFEITURA DE HULHA NEGRA"
  },
  {
    "code" : "83102574000106",
    "display" : "PREFEITURA MUNICIPAL DE RIO DO SUL"
  },
  {
    "code" : "02344726000177",
    "display" : "MUNICIPIO DE VILA NOVA DO PIAUI SECRETARIA DE SAUDE SANEA"
  },
  {
    "code" : "95995221000153",
    "display" : "MUNICIPIO DE ARABUTA"
  },
  {
    "code" : "24772246000140",
    "display" : "PREFEITURA MUNICIPAL DE LUCAS DO RIO VERDE"
  },
  {
    "code" : "18137935000180",
    "display" : "MUNICIPIO DE SAO GERALDO"
  },
  {
    "code" : "13654892000196",
    "display" : "MUNICIPIO DE COTEGIPE"
  },
  {
    "code" : "13717277000181",
    "display" : "PREFEITURA MUNICIPAL DE JUSSARA"
  },
  {
    "code" : "05646807000110",
    "display" : "MUNICIPIO DE VITORIA DO MEARIM"
  },
  {
    "code" : "75771295000107",
    "display" : "MUNICIPIO DE FAXINAL"
  },
  {
    "code" : "51885242000140",
    "display" : "MUNICIPIO DE CAMPINAS"
  },
  {
    "code" : "14106280000121",
    "display" : "MUNICIPIO DE ITUACU"
  },
  {
    "code" : "04465209000181",
    "display" : "PREFEITURA MUNICIPAL DE HUMAITA"
  },
  {
    "code" : "05077102000129",
    "display" : "MUNICIPIO DE ITUPIRANGA"
  },
  {
    "code" : "06198949000124",
    "display" : "MUNICIPIO DE SANTA INES"
  },
  {
    "code" : "82777236000101",
    "display" : "MUNICIPIO DE PONTE SERRADA"
  },
  {
    "code" : "13647557000160",
    "display" : "MUNICIPIO DE ITAPICURU"
  },
  {
    "code" : "46634366000113",
    "display" : "MUNICIPIO DE RIBEIRAO BRANCO"
  },
  {
    "code" : "18245183000170",
    "display" : "MUNICIPIO DE SANTANA DA VARGEM"
  },
  {
    "code" : "11097292000149",
    "display" : "PREFEITURA MUNICIPAL DE LIMOEIRO"
  },
  {
    "code" : "13698774000180",
    "display" : "MUNICIPIO DE EUCLIDES DA CUNHA"
  },
  {
    "code" : "13910203000167",
    "display" : "MUNICIPIO DE MARACAS"
  },
  {
    "code" : "21195755000169",
    "display" : "UNIVERSIDADE FEDERAL DE JUIZ DE FORA UFJF"
  },
  {
    "code" : "44229839000171",
    "display" : "MUNICIPIO DE SERRA AZUL"
  },
  {
    "code" : "82575812000120",
    "display" : "PREFEITURA MUNICIPAL DE PORTO BELO"
  },
  {
    "code" : "76974823000180",
    "display" : "PM DE SANTA ISABEL DO IVAI"
  },
  {
    "code" : "32001836000105",
    "display" : "MUNICIPIO DE SAO JOSE DO VALE DO RIO PRETO"
  },
  {
    "code" : "44569051000104",
    "display" : "MUNICIPIO DE QUINTANA"
  },
  {
    "code" : "18349936000198",
    "display" : "MUNICIPIO DE RIO DO PRADO"
  },
  {
    "code" : "14242200000165",
    "display" : "MUNICIPIO DE POCOES"
  },
  {
    "code" : "13982616000157",
    "display" : "MUNICIPIO DE SEBASTIAO LARANJEIRAS"
  },
  {
    "code" : "13811807000156",
    "display" : "MUNICIPIO DE UTINGA"
  },
  {
    "code" : "18260489000104",
    "display" : "PREFEITURA MUNICIPAL DE TUPACIGUARA"
  },
  {
    "code" : "01608475000128",
    "display" : "PREFEITURA MUNICIPAL DE VILA NOVA DOS MARTIRIOS"
  },
  {
    "code" : "14160378000167",
    "display" : "PREFEITURA MUNICIPAL DE URUCUCA"
  },
  {
    "code" : "87366159000102",
    "display" : "CENTRO DE REFERENCIA EM SINDROMES GRIPAIS"
  },
  {
    "code" : "10131720000140",
    "display" : "PREFEITURA MUNICIPAL DE CAETES"
  },
  {
    "code" : "46181376000140",
    "display" : "MUNICIPIO DE BARIRI"
  },
  {
    "code" : "01830793000139",
    "display" : "PREFEITURA MUNICIPAL DE ARAGUAINA"
  },
  {
    "code" : "67168856000141",
    "display" : "PREFEITURA MUNICIPAL DE ESTIVA GERBI"
  },
  {
    "code" : "16245375000151",
    "display" : "MUNICIPIO DE BONITO"
  },
  {
    "code" : "17744442000145",
    "display" : "PREFEITURA MUNICIPAL DE MERCES"
  },
  {
    "code" : "13109350000132",
    "display" : "PREFEITURA MUNICIPAL DE MARUIM"
  },
  {
    "code" : "46316600000164",
    "display" : "SECRETARIA DE SAUDE DE ITAQUAQUECETUBA"
  },
  {
    "code" : "46429379000150",
    "display" : "MUNICIPIO DE SAO JOAO DA BOA VISTA"
  },
  {
    "code" : "28919637000600",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE LAJE DO MURIAE"
  },
  {
    "code" : "13393178000191",
    "display" : "MUNICIPIO DE HELIOPOLIS"
  },
  {
    "code" : "06554885000157",
    "display" : "MUNICIPIO DE DEMERVAL LOBAO"
  },
  {
    "code" : "09084815000170",
    "display" : "MUNICIPIO DE PATOS"
  },
  {
    "code" : "11361235000125",
    "display" : "PREFEITURA MUNICIPAL DE PARNAMIRIM"
  },
  {
    "code" : "01602782000100",
    "display" : "MUNICIPIO DE DOM BOSCO"
  },
  {
    "code" : "18401059000157",
    "display" : "MUNICIPIO DE JOAO MONLEVADE"
  },
  {
    "code" : "44919918000104",
    "display" : "MUNICIPIO DE LUCELIA"
  },
  {
    "code" : "76920826000130",
    "display" : "MUNICIPIO DE SANTANA DO ITARARE"
  },
  {
    "code" : "84306604000150",
    "display" : "PREFEITURA MUNICIPAL DE CAPIXABA"
  },
  {
    "code" : "46694139000183",
    "display" : "MUNICIPIO DE JACAREI"
  },
  {
    "code" : "13676788000100",
    "display" : "MUNICIPIO DE CACULE"
  },
  {
    "code" : "02315375000176",
    "display" : "MUNICIPIO DE PATOS DO PIAUI SECRETARIA DE SAUDE E MEIOAMB"
  },
  {
    "code" : "01612637000100",
    "display" : "MUNICIPIO DE RIACHO DE SANTO ANTONIO"
  },
  {
    "code" : "92863000000133",
    "display" : "ASSOCIACAO CRISTA DE MOCOS DO RIO GRANDE DO SUL"
  },
  {
    "code" : "63762074000185",
    "display" : "MUNICIPIO DE MINISTRO ANDREAZZA"
  },
  {
    "code" : "05351606000195",
    "display" : "PREFEITURA MUNICIPAL DE VIGIA DE NAZARE"
  },
  {
    "code" : "02955271000126",
    "display" : "INSTITUTO ACQUA ACAO CIDADANIA QUALIDADE URBANA E AMBIEN"
  },
  {
    "code" : "15834732000154",
    "display" : "PREFEITURA MUNICIPAL DE ALTA FLORESTA DOESTE"
  },
  {
    "code" : "18277947000100",
    "display" : "PREFEITURA MUNICIPAL DE GUARDA MOR"
  },
  {
    "code" : "76105568000139",
    "display" : "MUNICIPIO DE QUATRO BARRAS"
  },
  {
    "code" : "03575727000195",
    "display" : "PREFEITURA MUNICIPAL DE ANAURILANDIA"
  },
  {
    "code" : "03238888000193",
    "display" : "PREFEITURA MUNICIPAL DE NOVO HORIZONTE DO NORTE"
  },
  {
    "code" : "88080379000138",
    "display" : "MUNICIPIO DE HERVAL"
  },
  {
    "code" : "07910755000172",
    "display" : "MUNICIPIO DE PACOTI"
  },
  {
    "code" : "13828504000146",
    "display" : "MUNICIPIO DE MURITIBA"
  },
  {
    "code" : "63761969000103",
    "display" : "PREFEITURA MUNICIPAL DE CASTANHEIRAS"
  },
  {
    "code" : "01830007000101",
    "display" : "MUNICIPIO DE SAO JOSE DO DIVINO SECRETARIA MUNICIPAL DE SA"
  },
  {
    "code" : "11361896000150",
    "display" : "MUNICIPIO DE SAO VICENTE FERRER"
  },
  {
    "code" : "13828371000108",
    "display" : "MUNICIPIO DE CONCEICAO DA FEIRA"
  },
  {
    "code" : "46634614000126",
    "display" : "PREFEITURA MUNICIPAL DE CERQUILHO"
  },
  {
    "code" : "13655436000160",
    "display" : "MUNICIPIO DE SAO DESIDERIO"
  },
  {
    "code" : "13654447000126",
    "display" : "MUNICIPIO DE CATOLANDIA"
  },
  {
    "code" : "07598592000134",
    "display" : "PREF M FRECHEIRINHA"
  },
  {
    "code" : "20310169000155",
    "display" : "CONSORCIO PUBLICO INTERMUNICIPAL DE SAUDE DA REDE DE URGENCI"
  },
  {
    "code" : "82928698000174",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13922570000180",
    "display" : "MUNICIPIO DE ANDARAI"
  },
  {
    "code" : "24859324000148",
    "display" : "PREFEITURA MUNICIPAL DE PEROLANDIA"
  },
  {
    "code" : "04629283000196",
    "display" : "MUNICIPIO DE BOA VISTA DO RAMOS"
  },
  {
    "code" : "02295772000123",
    "display" : "MUNICIPIO DE GOIAS"
  },
  {
    "code" : "39554597000151",
    "display" : "PREFEITURA MUNICIPAL COMENDADOR LEVY GASPARIAN"
  },
  {
    "code" : "02073211000180",
    "display" : "MUNICIPIO DE CROMINIA"
  },
  {
    "code" : "78200110000194",
    "display" : "PREFEITURA MUNICIPAL DE DOURADINA"
  },
  {
    "code" : "00394502015842",
    "display" : "MARINHA DO BRASIL"
  },
  {
    "code" : "01613513000130",
    "display" : "MUNICIPIO DE PORTO ALEGRE DO PIAUI"
  },
  {
    "code" : "01693184000185",
    "display" : "ACADEMIA DE SAUDE"
  },
  {
    "code" : "25212242000170",
    "display" : "MUNICIPIO DE MAMONAS"
  },
  {
    "code" : "08939936000194",
    "display" : "MUNICIPIO DE COREMAS"
  },
  {
    "code" : "13850342000142",
    "display" : "MUNICIPIO DE TAPEROA"
  },
  {
    "code" : "01612386000155",
    "display" : "PREFEITURA MUNICIPAL DE VILA LANGARO"
  },
  {
    "code" : "04628111000106",
    "display" : "PREFEITURA MUNICIPAL DE BERURI AM"
  },
  {
    "code" : "18558080000160",
    "display" : "MUNICIPIO DE ROCHEDO DE MINAS"
  },
  {
    "code" : "08349029000195",
    "display" : "MUNICIPIO DE OLHO DAGUA DO BORGES"
  },
  {
    "code" : "01006232000110",
    "display" : "PREFEITURA MUNICIPAL DE CONFINS"
  },
  {
    "code" : "01614977000161",
    "display" : "PREFEITURA MUNICIPAL DE REDUTO"
  },
  {
    "code" : "29138310002100",
    "display" : "SECRETARIA DE SAUDE"
  },
  {
    "code" : "82939422000191",
    "display" : "MUNICIPIO DE ERVAL VELHO"
  },
  {
    "code" : "46211702000115",
    "display" : "PACO MUNICIPAL PREFEITO DANIEL MARTINS ROMEIRA"
  },
  {
    "code" : "11097391000120",
    "display" : "MUNICIPIO DE CUMARU"
  },
  {
    "code" : "08898256000170",
    "display" : "MUNICIPIO DE MATARACA"
  },
  {
    "code" : "08869489000144",
    "display" : "PREFEITURA MUNICIPAL DE UMBUZEIRO"
  },
  {
    "code" : "01612549000108",
    "display" : "MUNICIPIO DE GUARACIAMA"
  },
  {
    "code" : "12464103000191",
    "display" : "PREFEITURA MUNICIPAL DE DEP IRAPUAN PINHEIRO"
  },
  {
    "code" : "87613048000153",
    "display" : "MUNICIPIO DE GIRUA"
  },
  {
    "code" : "92454800000109",
    "display" : "ACADEMIA DE SAUDE DE PRPGRESSO"
  },
  {
    "code" : "01612546000166",
    "display" : "MUNICIPIO DE ITAIPAVA DO GRAJAU"
  },
  {
    "code" : "06124408000151",
    "display" : "MUNICIPIO DE NINA RODRIGUES"
  },
  {
    "code" : "18008870000172",
    "display" : "PREFEITURA DE CAXAMBU"
  },
  {
    "code" : "00998376000137",
    "display" : "SMS DE SANTA CRUZ DO PIAUI"
  },
  {
    "code" : "13825492000104",
    "display" : "PREFEITURA MUNICIPAL DE LAJE"
  },
  {
    "code" : "46694121000181",
    "display" : "PREFEITURA MUNICIPAL DE SANTA BRANCA"
  },
  {
    "code" : "76022516000107",
    "display" : "PREFEITURA MUNICIPAL DE ANTONINA"
  },
  {
    "code" : "01612490000140",
    "display" : "MUNICIPIO DE PADRE CARVALHO"
  },
  {
    "code" : "16245334000165",
    "display" : "MUNICIPIO DE NOVA REDENCAO"
  },
  {
    "code" : "15023930000138",
    "display" : "PREFEITURA MUNICIPAL DE COLIDER"
  },
  {
    "code" : "88379763000136",
    "display" : "MUNICIPIO DE IGREJINHA"
  },
  {
    "code" : "00720553000119",
    "display" : "PMVJ"
  },
  {
    "code" : "08924037000118",
    "display" : "CADEIA PUBLICA DE BONITO DE SANTA FE PB"
  },
  {
    "code" : "17947631000115",
    "display" : "PREFEITURA MUNICIPAL"
  },
  {
    "code" : "08349094000110",
    "display" : "UNIDADE BASICA DE SAUDE MARIA EDELTRUDES DE ANDDRADE"
  },
  {
    "code" : "18092825000149",
    "display" : "CAPS PIRAPETINGA"
  },
  {
    "code" : "07707680000127",
    "display" : "MUNICIPIO DE HIDROLANDIA"
  },
  {
    "code" : "11358173000100",
    "display" : "PREFEITURA MUNICIPAL DE BREJINHO"
  },
  {
    "code" : "83102509000172",
    "display" : "MUNICIPIO DE MAFRA"
  },
  {
    "code" : "87530978000143",
    "display" : "MUNICIPIO DE CACHOEIRA DO SUL"
  },
  {
    "code" : "12334629000157",
    "display" : "MUNICIPIO DE CHA PRETA"
  },
  {
    "code" : "87613543000162",
    "display" : "MUNICIPIO DE SANADNUVA DE SANANDUVA"
  },
  {
    "code" : "13797188000192",
    "display" : "MUNICIPIO DE NAZARE"
  },
  {
    "code" : "18457242000174",
    "display" : "MUNICIPIO DE ITURAMA"
  },
  {
    "code" : "08167306000149",
    "display" : "MUNICIPIO DE NISIA FLORESTA"
  },
  {
    "code" : "02361201000140",
    "display" : "MUNICIPIO DE BARRAS SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "14147482000111",
    "display" : "MUNICIPIO DE ITAPITANGA"
  },
  {
    "code" : "11362779000101",
    "display" : "MUNICIPIO DE CAMUTANGA"
  },
  {
    "code" : "76966860000146",
    "display" : "MUNICIPIO DE JACAREZINHO"
  },
  {
    "code" : "76978881000181",
    "display" : "MUNICIPIO DE TERRA RICA"
  },
  {
    "code" : "22980940000127",
    "display" : "MUNICIPIO DE GARRAFAO DO NORTE"
  },
  {
    "code" : "11358140000152",
    "display" : "PREFEITURA MUNICIPAL DE SANTA TEREZINHA"
  },
  {
    "code" : "18691766000125",
    "display" : "MUNICIPIO DE ITATIAIUCU"
  },
  {
    "code" : "18116111000123",
    "display" : "PREFEITURA MUNICIPAL DE ARACAI"
  },
  {
    "code" : "95996187000131",
    "display" : "MUNICIPIO VARGEM BONITA"
  },
  {
    "code" : "14106553000138",
    "display" : "PREFEITURA MUNICIPAL DE CONTENDAS DO SINCORA"
  },
  {
    "code" : "04532057000192",
    "display" : "MUNICIPIO DE SANTO ANTONIO DO ICA"
  },
  {
    "code" : "18557587000108",
    "display" : "MUNICIPIO DE CONCEICAO DA BARRA DE MINAS"
  },
  {
    "code" : "18685438000116",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PIEDADE DO RIO GRANDE"
  },
  {
    "code" : "59766774000170",
    "display" : "CENTRO UNIVERSITARIO DAS FACULDADES ASSOCIADAS DE ENSINO FAE"
  },
  {
    "code" : "01613120000127",
    "display" : "MUNICIPIO DE CHAPADAO DO LAGEADO"
  },
  {
    "code" : "18296681000142",
    "display" : "MUNICIPIO DE POMPEU"
  },
  {
    "code" : "37465309000167",
    "display" : "MUNICIPIO DE COTRIGUACU"
  },
  {
    "code" : "18094797000107",
    "display" : "MUNICIPIO DE CARANDAI FP"
  },
  {
    "code" : "87242707000192",
    "display" : "MUNICIPIO DE BOM RETIRO DO SUL"
  },
  {
    "code" : "02304966000148",
    "display" : "MUNICIPIO DE PARNAGUA SECRETARIA"
  },
  {
    "code" : "18404871000136",
    "display" : "PREFEITURA MUNICIPAL DE MALACACHETA"
  },
  {
    "code" : "44892693000140",
    "display" : "PREFEITURA MUNICIPAL DE CARAPICUIBA"
  },
  {
    "code" : "08088247000113",
    "display" : "MUNICIPIO DE SANTANA DO SERIDO"
  },
  {
    "code" : "18094748000166",
    "display" : "PREFEITURA MUNICIPAL DE ALTO RIO DOCE"
  },
  {
    "code" : "75449579000173",
    "display" : "PREFEITURA MUNICIPAL DE RIBEIRAO CLARO"
  },
  {
    "code" : "13646740000141",
    "display" : "PREFEITURA MUNICIPAL DE ARAMARI"
  },
  {
    "code" : "03238631000131",
    "display" : "MUNICIPIO DE PEIXOTO DE AZEVEDO"
  },
  {
    "code" : "01149624000138",
    "display" : "MUNICIPIO DE BOM JESUS"
  },
  {
    "code" : "86689023000170",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE CISA AMERIOS 12 R S"
  },
  {
    "code" : "90152240000102",
    "display" : "MUNICIPIO DE CRISTAL"
  },
  {
    "code" : "83102731000175",
    "display" : "MUNICIPIO DE TROMBUDO CENTRAL"
  },
  {
    "code" : "00394536000643",
    "display" : "MINISTERIO DAS RELACOES EXTERIORES"
  },
  {
    "code" : "28741072000109",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE RIO BONITO"
  },
  {
    "code" : "55021455000185",
    "display" : "MUNICIPIO DE POA"
  },
  {
    "code" : "01615882000162",
    "display" : "FARMACIA MUNICIPAL DE IGUABA GRANDE"
  },
  {
    "code" : "01613464000136",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "13093786000180",
    "display" : "MUNICIPIO DE JAPARATUBA"
  },
  {
    "code" : "02699179000142",
    "display" : "MUNICIPIO DE NOVO SANTO ANTONIO SECRETARIA MUNICIPAL DE SAU"
  },
  {
    "code" : "04332995000149",
    "display" : "MUNICIPIO DE CAREIRO"
  },
  {
    "code" : "18303198000148",
    "display" : "PREFEITURA MUNICIPAL DE DOM JOAQUIM"
  },
  {
    "code" : "14235907000144",
    "display" : "MUNICIPIO DE CAIRU"
  },
  {
    "code" : "13119300000136",
    "display" : "PREFEITURA MUNICIPAL DE TOBIAS BARRETO"
  },
  {
    "code" : "00394544004920",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "07209245000172",
    "display" : "MUNICIPIO DE IPIRANGA DO NORTE"
  },
  {
    "code" : "05994552000186",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO LARGO DO PIAUI"
  },
  {
    "code" : "01612534000131",
    "display" : "MUNICIPIO DE BACURITUBA"
  },
  {
    "code" : "18659334000137",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO BELO"
  },
  {
    "code" : "23539463000121",
    "display" : "PREFEITURA MUNICIPAL DE PIRAPORA"
  },
  {
    "code" : "67363416000145",
    "display" : "MUNICIPIO DE TORRE DE PEDRA"
  },
  {
    "code" : "76920800000192",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "01576782000174",
    "display" : "AMBULATORIO COVID19"
  },
  {
    "code" : "88254875000160",
    "display" : "PREFEITURA MUNICIPAL DE NOVO HAMBURGO"
  },
  {
    "code" : "10279107000174",
    "display" : "MUNICIPIO DE CALUMBI"
  },
  {
    "code" : "10192441000196",
    "display" : "PREFEITUR MUNICIPAL DE JOAQUIM NABUCO"
  },
  {
    "code" : "12207437000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO BRAS"
  },
  {
    "code" : "03133097000107",
    "display" : "PREFEITURA MUNICIPAL DE ALTO GARCAS"
  },
  {
    "code" : "10091577000100",
    "display" : "MUNICIPIO DE SAO BENTO DO UNA"
  },
  {
    "code" : "82827999000101",
    "display" : "MUNICIPIO DE TANGARA"
  },
  {
    "code" : "03347127000170",
    "display" : "PREFEITURA MUNICIPAL DE GUIRATINGA"
  },
  {
    "code" : "14195358000121",
    "display" : "MUNICIPIO DE GANDU"
  },
  {
    "code" : "76206465000165",
    "display" : "MUNICIPIO DE MATELANDIA"
  },
  {
    "code" : "16233439000102",
    "display" : "MUNICIPIO DE EUNAPOLIS"
  },
  {
    "code" : "08778318000100",
    "display" : "MUNICIPIO DE ALHANDRA"
  },
  {
    "code" : "18349928000141",
    "display" : "MUNICIPIO DE JORDANIA"
  },
  {
    "code" : "31974558000100",
    "display" : "CONSORCIO PUBLICO INTERMUNICIPAL DE SAUDE DO MEDIO ESPINHACO"
  },
  {
    "code" : "18008193000192",
    "display" : "PREFEITURA MUNICIPAL DE PARAGUACU"
  },
  {
    "code" : "46634572000123",
    "display" : "MUNICIPIO DE CESARIO LANGE"
  },
  {
    "code" : "46787644000172",
    "display" : "PREFEITURA MUNICIPAL DE CAMPOS NOVOS PAULISTA"
  },
  {
    "code" : "76285329000108",
    "display" : "PREFEITURA MUNICIPAL DE MANDAGUACU"
  },
  {
    "code" : "03507555000112",
    "display" : "PREFEITURA DE SANTO ANTONIO DE LEVERGER"
  },
  {
    "code" : "13128814000158",
    "display" : "MUNICIPIO DE NOSSA SENHORA DO SOCORRO"
  },
  {
    "code" : "13922620000120",
    "display" : "MUNICIPIO DE ITAETE"
  },
  {
    "code" : "13889993000146",
    "display" : "MUNICIPIO DE IACU"
  },
  {
    "code" : "27165653000187",
    "display" : "MUNICIPIO DE JERONIMO MONTEIRO"
  },
  {
    "code" : "76339688000109",
    "display" : "CENTRO DE ATENCAO ESPECIALIZADA EM SAUDE MENTAL"
  },
  {
    "code" : "76285337000154",
    "display" : "MUNICIPIO DE IVATUBA"
  },
  {
    "code" : "01612388000144",
    "display" : "ARAPUA PREFEITURA MUNICIPAL"
  },
  {
    "code" : "76205806000188",
    "display" : "PREFEITURA DO MUNICIPIO DE TOLEDO"
  },
  {
    "code" : "07581322000110",
    "display" : "NNT COMERCIO E SERVICOS DE IMUNIZACAO"
  },
  {
    "code" : "03363227000190",
    "display" : "CASS MED CONSULTORIOS ASSOCIADOS S C LTDA"
  },
  {
    "code" : "76175926000180",
    "display" : "PREFEITURA MUNICIPAL DE CANDIDO DE ABREU"
  },
  {
    "code" : "01615393000100",
    "display" : "CRUZMALTINA PREFEITURA MUNICIPAL"
  },
  {
    "code" : "01612444000140",
    "display" : "ORTOCLINIC"
  },
  {
    "code" : "07849532000147",
    "display" : "MUNICIPIO DE TAUA"
  },
  {
    "code" : "12609221000140",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE CAMOCIM CPSM"
  },
  {
    "code" : "12850235000151",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE CASCAVEL CPS"
  },
  {
    "code" : "13427383000120",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE CRATEUS CPSM"
  },
  {
    "code" : "12939977000158",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE ITAPIPOCA CP"
  },
  {
    "code" : "80881931000185",
    "display" : "PREFEITURA MUNICIPAL DE IBEMA"
  },
  {
    "code" : "33331661000159",
    "display" : "MUNICIPIO DE NOVA IGUACU DE GOIAS"
  },
  {
    "code" : "13763396000170",
    "display" : "MUNICIPIO DE CRAVOLANDIA"
  },
  {
    "code" : "22516405000110",
    "display" : "PREFEITURA MUNICIPAL DE MINAS NOVAS"
  },
  {
    "code" : "45272366000158",
    "display" : "UNIMED DE ARARAQUARA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "90483058000126",
    "display" : "PREFEITURA MUNICIPAL DE CASEIROS"
  },
  {
    "code" : "07595572000100",
    "display" : "PREFEITURA MUNICIPAL DE FARIAS BRITO"
  },
  {
    "code" : "14120539000199",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE JANIO QUADROS"
  },
  {
    "code" : "87613287000103",
    "display" : "PREFEITURA MUNICIPAL DE MARCELINO RAMOS"
  },
  {
    "code" : "83108357000115",
    "display" : "MUNICIPIO DE BLUMENAU"
  },
  {
    "code" : "02922128000138",
    "display" : "PREFEITURA MUNICIPAL DE JUSSARA"
  },
  {
    "code" : "00394544010229",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA ALTO SOLIMOES"
  },
  {
    "code" : "18332619000169",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "19769660000160",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "02164804000151",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANCLERLANDIA"
  },
  {
    "code" : "18025957000158",
    "display" : "MUNICIPIO DE MARIA DA FE"
  },
  {
    "code" : "08865636000108",
    "display" : "MUNICIPIO DE AROEIRAS"
  },
  {
    "code" : "01611213000112",
    "display" : "MUNICIPIO DE OUROESTE"
  },
  {
    "code" : "12264628000183",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO ALEGRE"
  },
  {
    "code" : "13811476000154",
    "display" : "MUNICIPIO DE CAETITE"
  },
  {
    "code" : "46634358000177",
    "display" : "MUNICIPIO DE ITAPEVA"
  },
  {
    "code" : "87297271000139",
    "display" : "MUNICIPIO DE ARROIO DO MEIO"
  },
  {
    "code" : "18334318000174",
    "display" : "PREFEITURA MUNICIPAL DE POCRANE"
  },
  {
    "code" : "82916800000111",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "18675975000185",
    "display" : "PREFEITURA MUNICIPAL DE CAMBUI"
  },
  {
    "code" : "46203469000129",
    "display" : "CENTRO DE REABILITACAO FISICA ANTONIO CESAR DOS SANTOS"
  },
  {
    "code" : "04505509000147",
    "display" : "PREFEITURA MUNICPAL DE JAPURA"
  },
  {
    "code" : "44723674000190",
    "display" : "MUNICIPIO DE CAPIVARI"
  },
  {
    "code" : "00000729000168",
    "display" : "PREFEITURA MUNICIPAL DE RIO SONO"
  },
  {
    "code" : "01612344000114",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO CARU"
  },
  {
    "code" : "02070357000171",
    "display" : "PREFEITURA MUNICIPAL DE MIRACEMA DO TOCANTINS"
  },
  {
    "code" : "07977044000115",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "08874984000141",
    "display" : "MUNICIPIO DE CACIMBA DE AREIA"
  },
  {
    "code" : "17989386000109",
    "display" : "CONSORCIO PUBLICO INTERMUNICIPAL DE GESTAO DA AMUSEP PROA"
  },
  {
    "code" : "01612623000188",
    "display" : "MUNICIPIO DE SAO MIGUEL DA BAIXA GRANDE"
  },
  {
    "code" : "05196530000170",
    "display" : "PREFEITURA MUNICIPAL DE TOMEACU"
  },
  {
    "code" : "82777228000157",
    "display" : "MUNICIPIO DE OURO"
  },
  {
    "code" : "01612542000188",
    "display" : "MUNICIPIO DE PORTO RICO DO MARANHAO"
  },
  {
    "code" : "17723172000196",
    "display" : "MUNICIPIO DE GUARARA"
  },
  {
    "code" : "07535446000160",
    "display" : "MUNICIPIO DE RUSSAS"
  },
  {
    "code" : "01614088000102",
    "display" : "PREFEITURA MUNICIPAL DE FELIZ NATAL"
  },
  {
    "code" : "03503646000180",
    "display" : "FARMACIA BASICA DE TORIXOREU MT"
  },
  {
    "code" : "01373497000156",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE GUAPO"
  },
  {
    "code" : "46362661000168",
    "display" : "MUNICIPIO DE LEME"
  },
  {
    "code" : "09571854000100",
    "display" : "59 BATALHAO DE INFANTARIA MOTORIZADA"
  },
  {
    "code" : "82915026000124",
    "display" : "MUNICIPIO DE MARACAJA"
  },
  {
    "code" : "32370759000152",
    "display" : "MUNICIPIO DE PONTA GROSSA"
  },
  {
    "code" : "39547500000183",
    "display" : "C M DE DIAG POR IMAGEM MANOEL FERNANDO DE BRITO FIGUEIREDO"
  },
  {
    "code" : "08947699000103",
    "display" : "MUNICIPIO DE JACARAU"
  },
  {
    "code" : "08778326000156",
    "display" : "MUNICIPIO DE JOAO PESSOA"
  },
  {
    "code" : "08873226000109",
    "display" : "MUNICIPIO DE SAO JOSE DOS CORDEIROS"
  },
  {
    "code" : "01321850000154",
    "display" : "PREFEITURA MUNICIPAL DE APIACAS"
  },
  {
    "code" : "01614376000159",
    "display" : "MUNICIPIO DE PAIAL"
  },
  {
    "code" : "10114767000103",
    "display" : "PREFEITURA MUNICIPAL DE OROCO"
  },
  {
    "code" : "46634317000180",
    "display" : "MUNICIPIO DE BARRA DO TURVO"
  },
  {
    "code" : "01612547000100",
    "display" : "MUNICIPIO DE OLHOS DAGUA"
  },
  {
    "code" : "68020916000147",
    "display" : "PREFEITURA MUNICIPAL DE BERTIOGA"
  },
  {
    "code" : "92410422000153",
    "display" : "MUNICIPIO DE SAGRADA FAMILIA"
  },
  {
    "code" : "46634192000199",
    "display" : "MUNICIPIO DE CORONEL MACEDO"
  },
  {
    "code" : "04215993000170",
    "display" : "MUNICIPIO DE VALE DE SAO DOMINGOS"
  },
  {
    "code" : "78121902000173",
    "display" : "PREFEITURA MUNICIPAL DE BRAGANEY"
  },
  {
    "code" : "23086176000103",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "09074345000164",
    "display" : "MUNICIPIO DE SAO JOAO DO CARIRI"
  },
  {
    "code" : "10221786000120",
    "display" : "PREFEITURA MUNICIPAL DE NOVO PROGRESSO"
  },
  {
    "code" : "08741399000173",
    "display" : "UPA 24H UNIDADE DE PRONTO ATENDIMENTO PICUI"
  },
  {
    "code" : "13783279000179",
    "display" : "MUNICIPIO DE RIO DO PIRES"
  },
  {
    "code" : "18114272000692",
    "display" : "MUNICIPIO DE DIVINO"
  },
  {
    "code" : "13982632000140",
    "display" : "PSF DR ANTONIO ALBERTO SILVEIRA SANTOS"
  },
  {
    "code" : "44568277000190",
    "display" : "PREFEITURA MUNICIPAL DE HERCULANDIA"
  },
  {
    "code" : "48813638000178",
    "display" : "MUNICIPIO DE REGENTE FEIJO"
  },
  {
    "code" : "06314827000156",
    "display" : "PREFEITURA MUNICIPAL DE GONCALVES DIAS"
  },
  {
    "code" : "88124961000159",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DO LIVRAMENTO"
  },
  {
    "code" : "92902055000105",
    "display" : "PREFEITURA MUNICIPAL DE SAO VALENTIM DO SUL"
  },
  {
    "code" : "37464831000124",
    "display" : "MUNICIPIO DE NOVA MARINGA"
  },
  {
    "code" : "07954530000118",
    "display" : "SECRETARIA DA ADMINISTRACAO PENITENCIARIA"
  },
  {
    "code" : "05171921000130",
    "display" : "PREFEITURA MUNICIPAL DE INHANGAPI"
  },
  {
    "code" : "18567354000188",
    "display" : "PREFEITURA MUNICIPAL DE PORTO FIRME"
  },
  {
    "code" : "37344439000141",
    "display" : "PREFEITURA MUNICIPAL DE SUCUPIRA"
  },
  {
    "code" : "13095039000181",
    "display" : "PREFEITURA MUNICIPAL DE PIRAMBU"
  },
  {
    "code" : "18062208000109",
    "display" : "PREFEITURA MUNICIPAL DE JEQUITIBA"
  },
  {
    "code" : "17112061000143",
    "display" : "FARMACIA DE MINAS MESQUITA"
  },
  {
    "code" : "75368928000122",
    "display" : "MUNICIPIO DE MAMBORE"
  },
  {
    "code" : "16434292000100",
    "display" : "SECRETARIA MUNICIPAL DE APUAREMA"
  },
  {
    "code" : "00394544004172",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGINA PERNAMBUCO DSEI PE"
  },
  {
    "code" : "01153030000109",
    "display" : "MUNICIPIO DE INHUMAS"
  },
  {
    "code" : "00394429018581",
    "display" : "COMANDO DA AERONAUTICA"
  },
  {
    "code" : "11358124000160",
    "display" : "PREFEITURA MUNICIPAL DE TUPARETAMA"
  },
  {
    "code" : "98661366000106",
    "display" : "PREFEITURA MUNICIPAL DE VERA CRUZ"
  },
  {
    "code" : "01720262000193",
    "display" : "MUCIPIO DE IPIRANGA DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "01612595000107",
    "display" : "MUNICIPIO DE OLHO DAGUA DO PIAUI"
  },
  {
    "code" : "17361639000103",
    "display" : "MUNICIPIO DE PARAISO DAS AGUAS"
  },
  {
    "code" : "05296298000142",
    "display" : "PREFEITURA MUNICIPAL DE ICATU"
  },
  {
    "code" : "13885231000171",
    "display" : "PREFEITURA MUNICIPAL DE ESPLANADA"
  },
  {
    "code" : "13892187000127",
    "display" : "MUNICIPIO DE NOVA ITARANA"
  },
  {
    "code" : "08146425000115",
    "display" : "FARMACIA MUNICIPAL"
  },
  {
    "code" : "45089885000185",
    "display" : "PREFEITURA MUNICIPAL DE ELDORADO"
  },
  {
    "code" : "88818299000137",
    "display" : "PREFEITURA MUNICIPAL DE SAO MARCOS"
  },
  {
    "code" : "13858675000118",
    "display" : "MUNICIPIO DE NOVA CANAA"
  },
  {
    "code" : "75771287000152",
    "display" : "MUNICIPIO DE CAMBIRA"
  },
  {
    "code" : "18677609000165",
    "display" : "UNIDADE DE VIGILANCIA EM SAUDE"
  },
  {
    "code" : "45780087000103",
    "display" : "PREFEITURA MUNICIPAL DE VARZEA PAULISTA"
  },
  {
    "code" : "08924078000104",
    "display" : "SAMU DE UIRAUNA"
  },
  {
    "code" : "13128798001680",
    "display" : "SECRETARIA DE ESTADO DA SAUDE DE SERGIPE"
  },
  {
    "code" : "18008888000174",
    "display" : "PREFEITURA MUNICIPAL DE CONCEICAO DO RIO VERDE"
  },
  {
    "code" : "46634077000114",
    "display" : "UNIDADE BASICA DE SAUDE CENTRAL"
  },
  {
    "code" : "03889011000162",
    "display" : "PREFEITURA MUNICIPAL DE SETE QUEDAS"
  },
  {
    "code" : "14896759000109",
    "display" : "UNIDADE MOVEL DE NIVEL PRE HOSPITALAR AREA DE URGENCIAS"
  },
  {
    "code" : "13128798002147",
    "display" : "SECRETARIA DE ESTADO DA SEGURANCA PUBLICA"
  },
  {
    "code" : "13810841000106",
    "display" : "PREFEITURA MUNICIPAL DE MACAJUBA"
  },
  {
    "code" : "18242792000176",
    "display" : "MUNICIPIO DE POCO FUNDO"
  },
  {
    "code" : "18404962000171",
    "display" : "PREFEITURA MUNICIPAL DE PESCADOR"
  },
  {
    "code" : "25053430000100",
    "display" : "MUNICIPIO DE MIMOSO DE GOIAS"
  },
  {
    "code" : "14243463000199",
    "display" : "MUNICIPIO DE TREMEDAL"
  },
  {
    "code" : "16725962000148",
    "display" : "PREFEITURA MUNICIPAL DE PIMENTA"
  },
  {
    "code" : "59851543000165",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAQUIM DA BARRA"
  },
  {
    "code" : "45352267000186",
    "display" : "MUNICIPIO DE PONTAL"
  },
  {
    "code" : "94726312000120",
    "display" : "MUNICIPIO DE BARRA DO GUARITA"
  },
  {
    "code" : "01611007000102",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CRUZ DA ESPERANCA"
  },
  {
    "code" : "24644296000141",
    "display" : "MUNICIPIO DE JUTI"
  },
  {
    "code" : "01613372000156",
    "display" : "PREFEITURA MUNICIPAL DE JOSE GONCALVES DE MINAS"
  },
  {
    "code" : "07533656000119",
    "display" : "MUNICIPIO DE SAO GONCALO DO AMARANTE"
  },
  {
    "code" : "87455531001200",
    "display" : "MUNICIPIO DE PELOTAS"
  },
  {
    "code" : "01616836000188",
    "display" : "PREFEITURA MUNICIPAL DE ORATORIOS"
  },
  {
    "code" : "01617237000189",
    "display" : "MUNICIPIO DE MACUCO"
  },
  {
    "code" : "18128215000158",
    "display" : "VISA GUIDOVAL"
  },
  {
    "code" : "09084054000157",
    "display" : "PREFEITURA DO JUNCO DO SERIDO"
  },
  {
    "code" : "00946687000152",
    "display" : "MUNICIPIO DE SANTA ROSA DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "08870164000181",
    "display" : "MUNICIPIO DE CONGO"
  },
  {
    "code" : "87613220000179",
    "display" : "ACADEMIA DE SAUDE"
  },
  {
    "code" : "06342240000150",
    "display" : "PREFEITURA MUNICIPAL DE MIRINZAL"
  },
  {
    "code" : "06769798000117",
    "display" : "MUNICIPIO DE BARRA DO CORDA"
  },
  {
    "code" : "08078412000156",
    "display" : "MUNICIPIO DE SERRA CAIADA"
  },
  {
    "code" : "11938399000172",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DA REDE DE URG CENTRO SUL"
  },
  {
    "code" : "13828397000156",
    "display" : "MUNICIPIO DE CACHOEIRA"
  },
  {
    "code" : "45112224000123",
    "display" : "MUNICIPIO DE ESTRELA DOESTE"
  },
  {
    "code" : "90483082000165",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DA URTIGA"
  },
  {
    "code" : "17724360000139",
    "display" : "CENTRO MUNICIPAL DE FISIOTERAPIA"
  },
  {
    "code" : "45780079000159",
    "display" : "PREFEITURA MUNICIPAL DE JARINU"
  },
  {
    "code" : "17935412000116",
    "display" : "FARMACIA DE TODOS"
  },
  {
    "code" : "08111338000122",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE JARDIM DE ANGICOS"
  },
  {
    "code" : "01612384000166",
    "display" : "MUNICIPIO DE SAO JOSE DOS RAMOS"
  },
  {
    "code" : "25223009000192",
    "display" : "MUNICIPIO DE LONTRA"
  },
  {
    "code" : "28606630000123",
    "display" : "MUNICIPIO DE NOVA FRIBURGO"
  },
  {
    "code" : "83102665000133",
    "display" : "PREFEITURA MUNICIPAL DE LONTRAS"
  },
  {
    "code" : "92005560000157",
    "display" : "PREFEITURA MUNICIPAL DE JABOTICABA"
  },
  {
    "code" : "14126981000122",
    "display" : "PREFEITURA MUNICIPAL DE ENTRE RIOS"
  },
  {
    "code" : "05058441000168",
    "display" : "PREFEITURA MUNICIPAL DE ANANINDEUA"
  },
  {
    "code" : "23097454000128",
    "display" : "MUNICIPIO DE LAGOA GRANDE"
  },
  {
    "code" : "46578498000175",
    "display" : "MUNICIPIO DE ITANHAEM"
  },
  {
    "code" : "03563335000106",
    "display" : "MUNICIPIO DE APARECIDA DO TABOADO"
  },
  {
    "code" : "13769021000118",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PLANATINO"
  },
  {
    "code" : "44826840000183",
    "display" : "PREFEITURA MUNICIPAL DE RIO DAS PEDRAS"
  },
  {
    "code" : "76022490000199",
    "display" : "PREFEITURA MUNICIPAL DE MORRETES"
  },
  {
    "code" : "77819605000133",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DAS PALMEIRAS"
  },
  {
    "code" : "18363937000197",
    "display" : "MUNICIPIO DE BELO VALE"
  },
  {
    "code" : "06096655000191",
    "display" : "PREFEITURA MUNICIPAL DE AFONSO CUNHA"
  },
  {
    "code" : "77870475000163",
    "display" : "MUNICIPIO DE SAO JORGE DO PATROCINIO"
  },
  {
    "code" : "01067271000127",
    "display" : "MUNICIPIO DE ITARUMA"
  },
  {
    "code" : "01005917000141",
    "display" : "MUNICIPIO DE BELA VISTA DE GOIAS"
  },
  {
    "code" : "10438570000111",
    "display" : "ACADEMIA DE SAUDE AEROPORTO"
  },
  {
    "code" : "29172475000147",
    "display" : "FARMACIA POPULAR DO BRASIL"
  },
  {
    "code" : "13648480000143",
    "display" : "PREFEITURA MUNICIPAL DE SATIRO DIAS"
  },
  {
    "code" : "15024029000180",
    "display" : "MUNICIPIO DE SAO JOSE DOS QUATRO MARCOS"
  },
  {
    "code" : "82913211000180",
    "display" : "ACADEMIA DA SAUDE DE PRAIA GRANDE"
  },
  {
    "code" : "13348529000142",
    "display" : "MUNCIPIO DE MANSIDAO"
  },
  {
    "code" : "01625189000170",
    "display" : "PREFEITURA MUNICIPAL DE SEM PEIXE"
  },
  {
    "code" : "07598667000187",
    "display" : "PREFEITURA MUNICIPAL DE RERIUTABA"
  },
  {
    "code" : "88150495000186",
    "display" : "MUNICIPIO DE ESTEIO"
  },
  {
    "code" : "02377019000187",
    "display" : "MUNICIPIO DE AVELINO LOPES SECRETARIA DE SAUDE"
  },
  {
    "code" : "13097894000121",
    "display" : "MUNICIPIO DE INDIAROBA"
  },
  {
    "code" : "02439877000109",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CAMPO MAIOR"
  },
  {
    "code" : "92122753000198",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO HORTENCIO"
  },
  {
    "code" : "45299104000187",
    "display" : "PREFEITURA MUNICIPAL DE BATATAIS"
  },
  {
    "code" : "01612486000181",
    "display" : "MUNICIPIO DE SAO JOAO DAS MISSOES"
  },
  {
    "code" : "83026773000174",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE DIONISIO CERQUEIRA"
  },
  {
    "code" : "03073673000160",
    "display" : "PREFEITURA MUNICIPAL DE BONITO"
  },
  {
    "code" : "01165729000180",
    "display" : "MUNICIPIO DE JATAI"
  },
  {
    "code" : "00851855000126",
    "display" : "MUNICIPIO DE PALMEIRA DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "04144176000178",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE PUBLICA"
  },
  {
    "code" : "46415998000196",
    "display" : "MUNICIPIO DE SAO PEDRO"
  },
  {
    "code" : "15023898000190",
    "display" : "MUNICIPIO DE AGUA BOA"
  },
  {
    "code" : "18593103000178",
    "display" : "PREFEITURA MUNICIPAL DE MONTE CARMELO"
  },
  {
    "code" : "12332946000134",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "28576080000147",
    "display" : "MUNICIPIO DE BARRA DO PIRAI"
  },
  {
    "code" : "46710422000151",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ITUVERAVA"
  },
  {
    "code" : "18192252000125",
    "display" : "MUNICIPIO DE SANTA ROSA DA SERRA"
  },
  {
    "code" : "27744176000104",
    "display" : "MUNICIPIO DE MARILANDIA"
  },
  {
    "code" : "17349848000123",
    "display" : "MUNICIPIO DE MOJUI DOS CAMPOS"
  },
  {
    "code" : "13106935000107",
    "display" : "PREFEITURA MUNICIPAL DE POCO VERDE"
  },
  {
    "code" : "02110793000127",
    "display" : "SMS DE JAICOS"
  },
  {
    "code" : "15811318000120",
    "display" : "CENTRO DE ESPECIALIDADES MEDICAS DRA MARIA ELIZABETH G LOPES"
  },
  {
    "code" : "27167386000187",
    "display" : "PREFEITURA MUNICIPAL DE DORES DO RIO PRETO"
  },
  {
    "code" : "75461970000193",
    "display" : "PM DE PORTO RICO"
  },
  {
    "code" : "03773942000109",
    "display" : "MUNICIPIO DE PEDRA PRETA"
  },
  {
    "code" : "01616171000102",
    "display" : "PREFEITURA MUNICIPAL DE ARMACAO DOS BUZIOS"
  },
  {
    "code" : "07978042000140",
    "display" : "MUNICIPIO DE AURORA"
  },
  {
    "code" : "01614537000104",
    "display" : "MUNICIPIO DE ITINGA DO MARANHAO"
  },
  {
    "code" : "01612304000172",
    "display" : "PREFEITURA MUNICIPAL DE CAPIM"
  },
  {
    "code" : "23467889000117",
    "display" : "PREF M GRACA"
  },
  {
    "code" : "08944076000187",
    "display" : "ACADEMIA DE SAUDA DE OLHO DAGUA"
  },
  {
    "code" : "13627823000193",
    "display" : "PREFEITURA MUNICIPAL DE SERRA PRETA"
  },
  {
    "code" : "18535658000163",
    "display" : "FARMACIA MUNICIPAL DE MAR DE ESPANHA"
  },
  {
    "code" : "63787097000144",
    "display" : "MUNICIPIO DE URUPA"
  },
  {
    "code" : "08153462000150",
    "display" : "PREFEITURA MUNICIPAL DE MARTINS"
  },
  {
    "code" : "13095260000130",
    "display" : "PREFEITURA MUNICIPAL DE ARAUA"
  },
  {
    "code" : "45370087000127",
    "display" : "MUNICIPIO DE BARRINHA"
  },
  {
    "code" : "02215895000107",
    "display" : "PREFEITURA MUNICIPAL DE NIQUELANDIA"
  },
  {
    "code" : "01218643000179",
    "display" : "PREFEITURA MUNICIPAL DE VARJAO"
  },
  {
    "code" : "04092706000181",
    "display" : "PREFEITURA MUNICIPAL DE VILHENA"
  },
  {
    "code" : "16628154000162",
    "display" : "AMAZON CARDIO LTDA ME"
  },
  {
    "code" : "06376669000169",
    "display" : "MUNICIPIO DE ESPERANTINOPOLIS"
  },
  {
    "code" : "07063589000116",
    "display" : "PREFEITURA MUNICIPAL DE CAPISTRANO"
  },
  {
    "code" : "01626099000102",
    "display" : "MUNICIPIO DE MANARI"
  },
  {
    "code" : "13655659000128",
    "display" : "PREFEITURA MUNICIPAL DE TABOCAS DO BREJO VELHO"
  },
  {
    "code" : "18309724000187",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "46371654000122",
    "display" : "PREFEITURA MUNICIPAL DE SCPALMEIRAS"
  },
  {
    "code" : "25105339000183",
    "display" : "PREFEITURA MUNICIPAL DE TERESINA DE GOIAS"
  },
  {
    "code" : "87613402000140",
    "display" : "ACADEMIA DE SAUDE DE ITATIBA DO SUL"
  },
  {
    "code" : "44730331000152",
    "display" : "PREFEITURA MUNICIPAL DE COSMOPOLIS"
  },
  {
    "code" : "01614516000199",
    "display" : "MUNICIPIO DE CAMPOS DE JULIO"
  },
  {
    "code" : "03204187000133",
    "display" : "PREFEITURA MUNICIPAL DE PORTO DOS GAUCHOS"
  },
  {
    "code" : "01800465000190",
    "display" : "MUNICIPIO DE ESTRELA DO NORTE"
  },
  {
    "code" : "75969667000104",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "95719373000123",
    "display" : "PREFEITURA DO MUNICIPIO DE MERCEDES"
  },
  {
    "code" : "92411156000183",
    "display" : "CENTRO MUNICIPAL DE SAUDE AMETISTA DO SUL"
  },
  {
    "code" : "92406180000124",
    "display" : "PREFEITURA MUNICIPAL DE ERNESTINA"
  },
  {
    "code" : "28645786000113",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E HIGIENE"
  },
  {
    "code" : "45279635000108",
    "display" : "MUNICIPIO DE ATIBAIA"
  },
  {
    "code" : "45291234000173",
    "display" : "MUNICIPIO DE COLINA"
  },
  {
    "code" : "46223707000168",
    "display" : "PREFEITURA MUNICIPAL DE FARTURA"
  },
  {
    "code" : "46523114000117",
    "display" : "PREFEITURA DE EMBU DAS ARTES"
  },
  {
    "code" : "17966201000140",
    "display" : "FARMACIA DE MINAS DE MIRAI"
  },
  {
    "code" : "46634218000107",
    "display" : "PREFEITURA MUNICIPAL DE TAQUARITUBA"
  },
  {
    "code" : "45739083000173",
    "display" : "PREFEITURA MUNICIPAL DE ESPIRITO SANTO DO PINHAL"
  },
  {
    "code" : "15023963000188",
    "display" : "PREFEITURA MUNICIPAL DE NOVA BRASILANDIA"
  },
  {
    "code" : "18428862000185",
    "display" : "MUNICIPIO DE CAMPO FLORIDO"
  },
  {
    "code" : "01612337000112",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA GRANDE DO MARANHAO"
  },
  {
    "code" : "95990131000170",
    "display" : "PREFEITURA MUNICIPAL DE NOVA ITABERABA"
  },
  {
    "code" : "07598634000137",
    "display" : "MUNICIPIO DE SOBRAL"
  },
  {
    "code" : "82827353000124",
    "display" : "MUNICIPIO DE SALTO VELOSO"
  },
  {
    "code" : "17912015000129",
    "display" : "MUNICIPIO DE ALBERTINA"
  },
  {
    "code" : "80888688000127",
    "display" : "PREFEITURA MUNICIPAL DE LUIZIANA"
  },
  {
    "code" : "13910211000103",
    "display" : "MUNICIPIO JAGUAQUARA"
  },
  {
    "code" : "08290223000142",
    "display" : "VIGILANCIA SANITARIA EM SAUDE"
  },
  {
    "code" : "03227696000181",
    "display" : "CORPO DE BOMBEIROS MILITAR DO ESTADO DE MATO GROSSO DO SUL"
  },
  {
    "code" : "07731102000126",
    "display" : "MUNICIPIO DE PARAMBU"
  },
  {
    "code" : "04266498000190",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "10165165000177",
    "display" : "MUNICIPIO DE BUENOS AIRES"
  },
  {
    "code" : "16417784000198",
    "display" : "MUNICIPIO DE SERRA DO RAMALHO"
  },
  {
    "code" : "06997563000182",
    "display" : "PREFEITURA MUNICIPAL DE TASSO FRAGOSO"
  },
  {
    "code" : "18296665000150",
    "display" : "PREFEITURA MUNICIPAL MORADA NOVA DE MINAS"
  },
  {
    "code" : "03568433000136",
    "display" : "MUNICIPIO DE AMAMBAI"
  },
  {
    "code" : "02164820000144",
    "display" : "MUNICIPIO DE CACHOEIRA DE GOIAS"
  },
  {
    "code" : "03071229000105",
    "display" : "MUNICIPIO DE MARCOS PARENTE SECRETARIA DE SAUDE"
  },
  {
    "code" : "37388378000114",
    "display" : "PREFEITURA MUNICIPAL DE VILA BOA"
  },
  {
    "code" : "44853505000174",
    "display" : "PREFEITURA MUNICIPAL DE CAIABU"
  },
  {
    "code" : "13810833000160",
    "display" : "MUNICIPIO DE RUY BARBOSA"
  },
  {
    "code" : "18557561000151",
    "display" : "MUNICIPIO NAZARENO"
  },
  {
    "code" : "01606399000111",
    "display" : "MUNICIPIO DE CHUI"
  },
  {
    "code" : "01345909000144",
    "display" : "MUNICIPIO DE BURITI ALEGRE"
  },
  {
    "code" : "14147896000140",
    "display" : "MUNICIPIO DE IBICARAI"
  },
  {
    "code" : "13654413000131",
    "display" : "MUNICIPIO DE BAIANOPOLIS"
  },
  {
    "code" : "46634507000106",
    "display" : "PREFEITURA DA ESTANCIA TURISTICA DE SALTO"
  },
  {
    "code" : "08882730000175",
    "display" : "MUNICIPIO DE SAO JOSE DE ESPINHARAS"
  },
  {
    "code" : "87711503000153",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA INTERIOR SUL"
  },
  {
    "code" : "34860833000144",
    "display" : "UNIVERSIDADE DO ESTADO DO PARA UEP"
  },
  {
    "code" : "08042554000163",
    "display" : "INSTITUTO DE PROMOCAO E DE ASSISTENCIA A SAUDE DE SERVIDORES"
  },
  {
    "code" : "18243220000101",
    "display" : "PREFEITURA MUNICIPAL DE ALFENAS"
  },
  {
    "code" : "01736654000140",
    "display" : "CARIDADE DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "02394757000132",
    "display" : "MUNICIPIO DE PALMEIRAS DE GOIAS"
  },
  {
    "code" : "13844220000143",
    "display" : "MUNICIPIO DE RETIROLANDIA"
  },
  {
    "code" : "08161341000150",
    "display" : "PREFEITURA MUNICIPAL DE BAIA FORMOSA"
  },
  {
    "code" : "13904420000144",
    "display" : "MUNICIPIO DE NOVA SOURE"
  },
  {
    "code" : "18212084000192",
    "display" : "FUNDACAO DE ASSIST MEDICA E DE URGENCIA DE CONTAGEM"
  },
  {
    "code" : "06554836000114",
    "display" : "SMS DE NOVO ORIENTE DO PIAUI"
  },
  {
    "code" : "11286267000103",
    "display" : "MUNICIPIO DE LAGOA DO OURO"
  },
  {
    "code" : "88349238000178",
    "display" : "MUNICIPIO DE ENCANTADO"
  },
  {
    "code" : "15024003000132",
    "display" : "MUNICIPIO DE SINOP"
  },
  {
    "code" : "11040870000100",
    "display" : "MUNICIPIO DE EXU"
  },
  {
    "code" : "10167310000159",
    "display" : "PREFEITURA MUNICIPAL DE TRACUNHAEM"
  },
  {
    "code" : "18715466000139",
    "display" : "PREFEITURA MUNICIPAL DE ESMERALDAS"
  },
  {
    "code" : "18409177000101",
    "display" : "ACADEMIA DA SAUDE DE SAO SEBASTIAO DO MARANHAO"
  },
  {
    "code" : "16430951000130",
    "display" : "MUNICIPIO DE SAO FELIX DO CORIBE"
  },
  {
    "code" : "19279827000104",
    "display" : "MUNICIPIO DE CARANGOLA"
  },
  {
    "code" : "09164716000107",
    "display" : "MUNICIPIO DE BREJO DOS SANTOS"
  },
  {
    "code" : "18313858000171",
    "display" : "PREFEITURA MUNICIPAL DE ONCA DE PITANGUI"
  },
  {
    "code" : "05131081000182",
    "display" : "PREFEITURA MUNICIPAL DE ORIXIMINA"
  },
  {
    "code" : "08182313000110",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA NOVA"
  },
  {
    "code" : "13909247000177",
    "display" : "MUNICIPIO DE REMANSO"
  },
  {
    "code" : "18338210000150",
    "display" : "PREFEITURA MUNICIPAL DE PASSA VINTE"
  },
  {
    "code" : "17954041000110",
    "display" : "PREFEITURA MUNICIPAL DE MINDURI"
  },
  {
    "code" : "18244301000126",
    "display" : "MUNICIPIO DE LUMINARIAS"
  },
  {
    "code" : "29079480000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "87297990000150",
    "display" : "MUNICIPIO DE CRUZEIRO DO SUL"
  },
  {
    "code" : "01974088000105",
    "display" : "MUNICIPIO DE PRIMAVERA DO LESTE"
  },
  {
    "code" : "46612032000149",
    "display" : "PREFEITURA MUNICIPAL DE MIRASSOL"
  },
  {
    "code" : "94704129000124",
    "display" : "PREFEITURA MUNICIPAL DE ENGENHO VELHO"
  },
  {
    "code" : "25086828000135",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE SAMPAIO"
  },
  {
    "code" : "07606478000109",
    "display" : "PREF M GUARAMIRANGA"
  },
  {
    "code" : "01612629000155",
    "display" : "PREFEITURA MUNICIPAL DE OLINDA DO MARANHAO"
  },
  {
    "code" : "05149125000100",
    "display" : "MUNICIPIO DE NOVA TIMBOTEUA"
  },
  {
    "code" : "07693989000105",
    "display" : "PREF M MONSENHOR TABOSA"
  },
  {
    "code" : "88597984000180",
    "display" : "PREFEITURA MUNICIPAL DE SERAFINA CORREA"
  },
  {
    "code" : "45116092000108",
    "display" : "MUNICIPIO DE MERIDIANO"
  },
  {
    "code" : "03238862000145",
    "display" : "PREFEITURA MUNICIPAL DE VILA RICA"
  },
  {
    "code" : "07982028000110",
    "display" : "MUNICIPIO DE INDEPENDENCIA"
  },
  {
    "code" : "18279125000168",
    "display" : "PREFEITURA MUNICIPAL DE LASSANCE"
  },
  {
    "code" : "95595120000195",
    "display" : "PREFEITURA MUNICIPAL DE DIAMANTE DO SUL"
  },
  {
    "code" : "63762009000150",
    "display" : "PREFEITURA MUNICIPAL DE NOVO HORIZONTE"
  },
  {
    "code" : "04884482000140",
    "display" : "PREFEITURA MUNICIPAL DE CACHOEIRA DO ARARI"
  },
  {
    "code" : "01612413000190",
    "display" : "PREFEITURA MUNICIPAL DE RIO BRANCO DO IVAI"
  },
  {
    "code" : "76105576000185",
    "display" : "PREFEITURA MUNICIPAL DE RIO BRANCO DO SUL"
  },
  {
    "code" : "08358053000190",
    "display" : "PREFEITURA MUNICIPAL DE PORTALEGRE"
  },
  {
    "code" : "13674148000153",
    "display" : "PREFEITURA MUNICIPAL DE JUSSIAPE"
  },
  {
    "code" : "24082016000159",
    "display" : "HOSPITAL DAS CLINICAS DA FACULDADE DE MEDICINA DE MARILIA"
  },
  {
    "code" : "94068418000184",
    "display" : "PREFEITURA MUNICIPAL DE MARIANA PIMENTEL"
  },
  {
    "code" : "08079774000161",
    "display" : "PREFEITURA MUNICIPAL DE SAO PAULO DO POTENGI"
  },
  {
    "code" : "07271240000170",
    "display" : "ASSOCIACAO BENEFICIENTE CEARENSE DE REABILITACAO"
  },
  {
    "code" : "90256660000120",
    "display" : "PREFEITURA MUNICIPAL DE TERRA DE AREIA"
  },
  {
    "code" : "88661400000199",
    "display" : "PREFEITURA MUNICIPAL DE TEUTONIA"
  },
  {
    "code" : "01539271000182",
    "display" : "PREFEITURA MUNICIPAL DE TOROPI"
  },
  {
    "code" : "87876801000101",
    "display" : "PREFEITURA MUNICIPAL DE TORRES"
  },
  {
    "code" : "13104732000173",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS"
  },
  {
    "code" : "13118435000187",
    "display" : "PREF MUN DE SAO FRANCISCO"
  },
  {
    "code" : "13110564000129",
    "display" : "PREFEITURA MUNICIPAL DE AMPARO DE SAO FRANCISCO"
  },
  {
    "code" : "13000609000102",
    "display" : "PREFEITURA MUNICIPAL DE AQUIDABA"
  },
  {
    "code" : "92451038000107",
    "display" : "PREFEITURA MUNICIPAL DE MORMACO"
  },
  {
    "code" : "08885139000171",
    "display" : "PREFEITURA MUNICIPAL DE IGARACY"
  },
  {
    "code" : "01613167000190",
    "display" : "PREFEITURA MUNICIPAL DE TAMARANA"
  },
  {
    "code" : "01494178000107",
    "display" : "PREFEITURA MUNICIPAL DE GUARINOS"
  },
  {
    "code" : "01105329000180",
    "display" : "PREFEITURA MUNICIPAL DE HIDROLANDIA"
  },
  {
    "code" : "75967760000171",
    "display" : "PREFEITURA MUNICIPAL DE UNIAO DA VITORIA"
  },
  {
    "code" : "02926388000181",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PONTE NOVA"
  },
  {
    "code" : "08924060000102",
    "display" : "PREFEITURA MUNICIPAL DE TRIUNFO"
  },
  {
    "code" : "17710690000175",
    "display" : "PREFEITURA MUNICIPAL DE VOLTA GRANDE"
  },
  {
    "code" : "01020881000175",
    "display" : "PREFEITURA MUNICIPAL DE DELTA"
  },
  {
    "code" : "16788309000128",
    "display" : "POSTO DE SAUDE DE CABRESTOS"
  },
  {
    "code" : "18837278000183",
    "display" : "PREFEITURA MUNICIPAL DE ABRE CAMPO"
  },
  {
    "code" : "18114256000195",
    "display" : "PREFEITURA MUNICIPAL DE CAIANA"
  },
  {
    "code" : "11348570000193",
    "display" : "PREFEITURA MUNICIPAL DE VERDEJANTE"
  },
  {
    "code" : "10091593000100",
    "display" : "MUNICIPIO DE TAQUARITINGA DO NORTE"
  },
  {
    "code" : "07540925000174",
    "display" : "PREFEITURA MUNICIPAL DE CATARINA"
  },
  {
    "code" : "10373890000130",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SERTANIA"
  },
  {
    "code" : "03507571000105",
    "display" : "PREFEITURA MUNICIPAL DE ACORIZAL"
  },
  {
    "code" : "16781346000104",
    "display" : "PREFEITURA MUNICIPAL DE PIUMHI"
  },
  {
    "code" : "16726028000140",
    "display" : "PREFEITURA MUNICIPAL DE CAPITOLIO"
  },
  {
    "code" : "18241778000158",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO BATISTA DO GLORIA"
  },
  {
    "code" : "18404970000118",
    "display" : "PREFEITURA MUNICIPAL DE POTE"
  },
  {
    "code" : "44951515000142",
    "display" : "PREFEITURA MUNICIPAL DE TEODORO SAMPAIO"
  },
  {
    "code" : "27167444000172",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANTA TERESA ES"
  },
  {
    "code" : "18307454000175",
    "display" : "PREFEITURA MUNICIPAL DE SABINOPOLIS"
  },
  {
    "code" : "17754110000141",
    "display" : "PREFEITURA MUNICIPAL DE SENADOR MODESTINO GONCALVES"
  },
  {
    "code" : "02385839000110",
    "display" : "MUNICIPIO DE ORIZONA"
  },
  {
    "code" : "08931495000184",
    "display" : "PREFEITURA MUNICIPAL DE FERICO"
  },
  {
    "code" : "08919490000136",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "18507079000107",
    "display" : "PREFEITURA MUNICIPAL DE NACIP RAYDAN"
  },
  {
    "code" : "18409227000150",
    "display" : "PREFEITURA MUNICIPAL DE PECANHA"
  },
  {
    "code" : "18413161000172",
    "display" : "PREFEITURA MUNICIPAL DE RESPLENDOR"
  },
  {
    "code" : "21078563000172",
    "display" : "PREFEITURA MUNICIPAL DE TUMIRITINGA"
  },
  {
    "code" : "08491557000184",
    "display" : "FUNDACAO EST DA CRIANCA E DO ADOLESCENTE"
  },
  {
    "code" : "54715222000110",
    "display" : "VITALIS LABORATORIO DE ANALISE CLINICAS SC LTDA"
  },
  {
    "code" : "46634580000170",
    "display" : "PREFEITURA MUNICIPAL DE PORANGABA"
  },
  {
    "code" : "46478053000113",
    "display" : "PREFEITURA MUNICIPAL DE RINOPOLIS"
  },
  {
    "code" : "90256686000179",
    "display" : "PREFEITURA MUNICIPAL DE CIDREIRA"
  },
  {
    "code" : "01613501000106",
    "display" : "PREFEITURA MUNICIPAL DE MAMPITUBA"
  },
  {
    "code" : "60003761000129",
    "display" : "FUNDACAO FACULDADE REG DE MEDICINA DE SAO JOSE DO RIO PRETO"
  },
  {
    "code" : "45124344000140",
    "display" : "PREFEITURA MUNICIPAL DE CATIGUA"
  },
  {
    "code" : "45162054000191",
    "display" : "PREFEITURA MUNICIPAL DE COSMORAMA"
  },
  {
    "code" : "44723757000189",
    "display" : "PREFEITURA MUNICIPAL DE RAFARD"
  },
  {
    "code" : "65711988000142",
    "display" : "PREFEITURA MUNICIPAL DE DIRCE REIS"
  },
  {
    "code" : "48318182000170",
    "display" : "PREFEITURA MUNICIPAL DE DOLCINOPOLIS"
  },
  {
    "code" : "44751725000197",
    "display" : "PREF MUN DE STA CRUZ CONCEICAO"
  },
  {
    "code" : "45732377000173",
    "display" : "PREFEITURA MUNICIPAL DE SANTA GERTRUDES"
  },
  {
    "code" : "45140431000191",
    "display" : "PREFEITURA MUNICIPAL DE ADOLFO"
  },
  {
    "code" : "45117116000143",
    "display" : "PREFEITURA MUNICIPAL DE ARIRANHA"
  },
  {
    "code" : "45093267000109",
    "display" : "PREFEITURA MUNICIPAL DE BADY BASSITT"
  },
  {
    "code" : "76580968000104",
    "display" : "ASSOC PROT MAT INFANCIA SAZA LATTES"
  },
  {
    "code" : "76882612000117",
    "display" : "CLINICA PARANAENSE DE ASSISTENCIA MEDICA LTDA"
  },
  {
    "code" : "83102277000152",
    "display" : "MUNICIPIO DE ITAJAI"
  },
  {
    "code" : "07598691000116",
    "display" : "PREFEITURA MUNICIPAL DE MASSAPE"
  },
  {
    "code" : "76603695000168",
    "display" : "LABORATORIO DE PARASITOLOGIA E ANALISES CLINICAS LTDA EPP"
  },
  {
    "code" : "75658377000131",
    "display" : "PREFEITURA MUNICIPAL DE ARAPOTI"
  },
  {
    "code" : "28695658000184",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "45780061000157",
    "display" : "PREFEITURA MUNICIPAL DE ITUPEVA"
  },
  {
    "code" : "03543912000106",
    "display" : "SMS DE FRONTEIRAS"
  },
  {
    "code" : "46482857000196",
    "display" : "PREFEITURA MUNICIPAL DA ESTANCIA BALNEARIA DE UBATUBA"
  },
  {
    "code" : "01614225000109",
    "display" : "PREFEITURA MUNICIPAL DE SAPEZAL"
  },
  {
    "code" : "45321460000150",
    "display" : "MUNICIPIO DE IBITINGA"
  },
  {
    "code" : "49979255000137",
    "display" : "PREFEITURA MUNICIPAL DE ITAPOLIS"
  },
  {
    "code" : "45358058000140",
    "display" : "FUNDACAO UNIVERSIDADE FEDERAL DE SAO CARLOS"
  },
  {
    "code" : "44780609000104",
    "display" : "MUNICIPIO DA ESTANCIA TURISTICA DE BARRETOS"
  },
  {
    "code" : "82892282000143",
    "display" : "PREF MUN FLORIANOPOLIS SMS FMS"
  },
  {
    "code" : "01613169000180",
    "display" : "PREFEITURA MUNICIPAL DE NOVA BELEM"
  },
  {
    "code" : "01613130000162",
    "display" : "PREFEITURA MUNICIPAL DE PIEDADE DE CARATINGA"
  },
  {
    "code" : "04378330000176",
    "display" : "CORPO DE BOMBEIROS DA POLICIA MILITAR DO ESTADO DE SAO PAULO"
  },
  {
    "code" : "08778268002104",
    "display" : "FUNDACAO DE SAUDE DO ESTADO DA PARAIBA"
  },
  {
    "code" : "08902934000120",
    "display" : "PREFEITURA MUNICIPAL DE CRUZ DO ESPIRITO SANTO"
  },
  {
    "code" : "08732182000105",
    "display" : "PREFEITURA MUNICIPAL DE CUBATI"
  },
  {
    "code" : "18303164000153",
    "display" : "PREFEITURA MUNICIPAL DE ALVORADA DE MINAS"
  },
  {
    "code" : "95583555000110",
    "display" : "MUNICIPIO DE IRACEMA DO OESTE"
  },
  {
    "code" : "17963083000117",
    "display" : "PREFEITURA MUNICIPAL DE ARACUAI"
  },
  {
    "code" : "15072663000199",
    "display" : "PREFEITURA MUNICIPAL DE JUARA"
  },
  {
    "code" : "18312975000110",
    "display" : "PREFEITURA MUNICIPAL DE SAO FRANCISCO DE PAULA"
  },
  {
    "code" : "12228904000158",
    "display" : "PREFEITURA MUNICIPAL DE MAJOR IZIDORO"
  },
  {
    "code" : "22812960000199",
    "display" : "PREFEITURA MUNICIPAL DE APUI"
  },
  {
    "code" : "46189734000161",
    "display" : "PREFEITURA MUNICIPAL DE BORACEIA"
  },
  {
    "code" : "92902154000197",
    "display" : "MUNICIPIO DE UNIAO DA SERRA"
  },
  {
    "code" : "06014005000150",
    "display" : "PREFEITURA MUNICIPAL DE OLHO DAGUA DAS CUNHAS"
  },
  {
    "code" : "27167394000123",
    "display" : "MUNICIPIO DE IUNA"
  },
  {
    "code" : "14235048000193",
    "display" : "MUNICIPIO DE GONGOGI"
  },
  {
    "code" : "26753145000157",
    "display" : "MUNICIPIO DE SAO FELIX DO TOCANTINS"
  },
  {
    "code" : "04641551000195",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE MANAQUIRI"
  },
  {
    "code" : "33919960000109",
    "display" : "PREFEITURA MUNICIPAL DE MADRE DE DEUS"
  },
  {
    "code" : "92410562000121",
    "display" : "ACADEMIA DE SAUDE DE BOA VISTA DAS MISSOES"
  },
  {
    "code" : "08113995000109",
    "display" : "MUNICIPIO DE PEDRA PRETA"
  },
  {
    "code" : "27174101000135",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E SANEAMENTO"
  },
  {
    "code" : "01068014000100",
    "display" : "MUNICIPIO DE SAO DOMINGOS"
  },
  {
    "code" : "00394544004253",
    "display" : "POLO BASE XUCURUS CARIRI"
  },
  {
    "code" : "83024505000113",
    "display" : "PREFEITURA MUNICIPAL DE SEARA"
  },
  {
    "code" : "14199921000130",
    "display" : "MUNICIPIO DE SANTA INES"
  },
  {
    "code" : "13982640000196",
    "display" : "PREFEITURA MUNICIPAL DE GUANAMBI"
  },
  {
    "code" : "08787392000192",
    "display" : "MUNICIPIO DE TACIMA"
  },
  {
    "code" : "17702499000181",
    "display" : "MUNICIPIO DE CATAGUASES"
  },
  {
    "code" : "32190092000106",
    "display" : "FUNDACAO EDUCACIONAL SERRA DOS ORGAOS"
  },
  {
    "code" : "20920575000130",
    "display" : "FARMACIA PUBLICA DE PAINS"
  },
  {
    "code" : "82572207000103",
    "display" : "PREFEITURA MUNICIPAL DE ITAPEMA"
  },
  {
    "code" : "17733643000147",
    "display" : "MUNICIPIO DE LEOPOLDINA"
  },
  {
    "code" : "52846144000167",
    "display" : "MUNICIPIO DE MONTE ALEGRE DO SUL"
  },
  {
    "code" : "06997571000129",
    "display" : "MUNICIPIO DE ALTO PARNAIBA"
  },
  {
    "code" : "02321883000167",
    "display" : "MUNICIPIO DE TURVANIA"
  },
  {
    "code" : "87613055000155",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "08920126000196",
    "display" : "MUNICIPIO DE BELEMDO BREJO DO CRUZ"
  },
  {
    "code" : "02970115000134",
    "display" : "MUNICIPIO DE LAGOINHA DO PIAUI SECRETARIA MUNICIPAL DE SAUD"
  },
  {
    "code" : "72836588000129",
    "display" : "MUNICIPIO DE VALPARAISO"
  },
  {
    "code" : "00922402000143",
    "display" : "MUNICIPIO DE CRISTINO CASTRO SECRETARIA DE SAUDE"
  },
  {
    "code" : "88696810000175",
    "display" : "POSTO DE SAUDE PACHECA"
  },
  {
    "code" : "83024687000122",
    "display" : "MUNICIPIO DE ANCHIETA"
  },
  {
    "code" : "17955386000198",
    "display" : "PREFEITURA MUNICIPAL DE CAMBUQUIRA"
  },
  {
    "code" : "76966852000108",
    "display" : "PREFEITURA MUNICIPAL DE QUATIGUA"
  },
  {
    "code" : "28176998000441",
    "display" : "3 POLICLINICA MILITAR DO CORPO DE BOMBEIROS DO ESTADO DO RJ"
  },
  {
    "code" : "18160044000144",
    "display" : "HOSPITAL MUNICIPAL NOSSA SENHORA DA ABADIA"
  },
  {
    "code" : "61585865000151",
    "display" : "RAIA DROGASIL S A"
  },
  {
    "code" : "18303271000181",
    "display" : "MUNICIPIO DE SERRO"
  },
  {
    "code" : "27080605000196",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "17912023000175",
    "display" : "MUNICIPIO DE BORDA DA MATA"
  },
  {
    "code" : "13894902000160",
    "display" : "MUNICIPIO DE IRAMAIA"
  },
  {
    "code" : "95991097000158",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CERRO NEGRO"
  },
  {
    "code" : "13677109000100",
    "display" : "MUNICIPIO DE JACARACI"
  },
  {
    "code" : "46200853000178",
    "display" : "MUNICIPIO DE MACATUBA"
  },
  {
    "code" : "46634143000156",
    "display" : "PREFEITURA MUNICIPAL DE BOFETE"
  },
  {
    "code" : "01761113000172",
    "display" : "MUNICIPIO DE SANTA ROSA DE GOIAS"
  },
  {
    "code" : "11361730000134",
    "display" : "MUNICIPIO DE SANTA MARIA DO CAMBUCA"
  },
  {
    "code" : "06460018000152",
    "display" : "MUNICIPIO DE SAO LUIS GONZAGAGA DO MARANHAO"
  },
  {
    "code" : "08919425000100",
    "display" : "MUNICIPIO DE SOLEDADE"
  },
  {
    "code" : "14694400000159",
    "display" : "MUNICIPIO DE LENCOIS"
  },
  {
    "code" : "18316265000169",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE RIO DOCE"
  },
  {
    "code" : "06184253000149",
    "display" : "PREFEITURA MUNICIPAL DE PEDREIRAS"
  },
  {
    "code" : "20905865000104",
    "display" : "PREFEITURA MUNICIPAL DE INHAPIM"
  },
  {
    "code" : "01978212000100",
    "display" : "PREFEITURA MUNICIPAL TERRA NOVA DO NORTE"
  },
  {
    "code" : "08924581000160",
    "display" : "PREFEITURA MUNICIPAL DE BAYEUX"
  },
  {
    "code" : "07620701000172",
    "display" : "MUNICIPIO DE BREJO SANTO"
  },
  {
    "code" : "08740102000155",
    "display" : "MUNICIPIO DE OLIVEDOS"
  },
  {
    "code" : "00965145000127",
    "display" : "PREFEITURA MUNICIPAL DE COCALINHO"
  },
  {
    "code" : "01612441000107",
    "display" : "PREFEITURA MUNICIPAL DE BELA VISTA DA CAROBA"
  },
  {
    "code" : "94703980000132",
    "display" : "PREFEITURA MUNICIPAL DE COQUEIROS DO SUL"
  },
  {
    "code" : "92410448000100",
    "display" : "MUNICIPIO DE LAEADO DO BUGRE RS"
  },
  {
    "code" : "11256088000123",
    "display" : "MUNICIPIO DE CAPOEIRAS"
  },
  {
    "code" : "06554786000256",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "14106561000184",
    "display" : "MUNICIPIO DE MALHADA DE PEDRAS"
  },
  {
    "code" : "04628376000104",
    "display" : "PREFEITURA MUNICIPAL DE ITAMARATI"
  },
  {
    "code" : "06208946000124",
    "display" : "MUNICIPIO DE PORTO FRANCO"
  },
  {
    "code" : "00001602000163",
    "display" : "MUNICIPIO DE NOVA OLINDA"
  },
  {
    "code" : "75743377000130",
    "display" : "MUNICIPIO DE ASTORGA"
  },
  {
    "code" : "00394544003877",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "37465200000120",
    "display" : "MUNICIPIO DE CANABRAVA DO NORTE"
  },
  {
    "code" : "01067248000132",
    "display" : "PREFEITURA MUNICIPAL DE ISRAELANDIA"
  },
  {
    "code" : "01631059000140",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE LUZINOPOLIS"
  },
  {
    "code" : "01612370000142",
    "display" : "PREFEITURA MUNICIPAL DE CATAS ALTAS"
  },
  {
    "code" : "20716627000150",
    "display" : "PREFEITURA MUNICIPAL DE GRAO MOGOL"
  },
  {
    "code" : "46756029000107",
    "display" : "MUNICIPIO DE SALES OLIVEIRA"
  },
  {
    "code" : "37420718000147",
    "display" : "PREFEITURA MUNICIPAL DE BRASILANDIA"
  },
  {
    "code" : "13761721000166",
    "display" : "MUNICIPIO DE ALCOBACA"
  },
  {
    "code" : "45281144000100",
    "display" : "MUNICIPIO DE ITAPIRA"
  },
  {
    "code" : "01680880000157",
    "display" : "MUNICIPIO DE SAO JOSE DO PEIXE SECRETARIA DE SAUDE"
  },
  {
    "code" : "04588596000143",
    "display" : "MUNICIPIO DE JURUA"
  },
  {
    "code" : "36497469000125",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "93539187000187",
    "display" : "PREFEITURA MUNICIPAL DE CARLOS GOMES"
  },
  {
    "code" : "04274064000131",
    "display" : "MUNICIPIO DE MANACAPURU"
  },
  {
    "code" : "18187823000133",
    "display" : "FARMACIA DE MINAS DE NOVA RESENDE"
  },
  {
    "code" : "76179829000165",
    "display" : "MUNICIPIO DE PALMEIRA"
  },
  {
    "code" : "01118850000151",
    "display" : "MUNICIPIO DE CORUMBA DE GOIAS"
  },
  {
    "code" : "25064080000170",
    "display" : "MUNICIPIO DE ESPERANTINA"
  },
  {
    "code" : "01067131000159",
    "display" : "MUNICIPIO DE BALIZA"
  },
  {
    "code" : "04262762000117",
    "display" : "PREFEITURA MUNICIPAL DE ANORI"
  },
  {
    "code" : "45142353000164",
    "display" : "PREFEITURA MUNICIPAL DE BALSAMO"
  },
  {
    "code" : "13127340000120",
    "display" : "SECRETARIA DE ESTADO DE ADMINISTRACAO PENITENCIARIA SEAP"
  },
  {
    "code" : "01113937000136",
    "display" : "MUNICIPIO DE ANGELANDIA"
  },
  {
    "code" : "18585570000156",
    "display" : "PREFEITURA MUNICIPAL DE PRATINHA"
  },
  {
    "code" : "17695032000151",
    "display" : "MUNICIPIO DE FELIXLANDIA"
  },
  {
    "code" : "76205640000108",
    "display" : "MUNICIPIO DE DOIS VIZINHOS"
  },
  {
    "code" : "83102673000180",
    "display" : "EQUIPE DE REABILITACAO DOMICILIAR"
  },
  {
    "code" : "10184703000170",
    "display" : "MUNICIPIO DE BELEM DE MARIA"
  },
  {
    "code" : "76282698000147",
    "display" : "PREFEITURA MUNICIPAL DE ITAMBE"
  },
  {
    "code" : "87838330000139",
    "display" : "MUNICIPIO DE FELIZ"
  },
  {
    "code" : "76105592000178",
    "display" : "ACADEMIA DE SAUDE SAO MARCOS"
  },
  {
    "code" : "46634234000191",
    "display" : "MUNICIPIO DE ANGATUBA"
  },
  {
    "code" : "03648532000128",
    "display" : "ESF DR EVANDRO COSTA RIBEIRO"
  },
  {
    "code" : "82930181000110",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE URUSSANGA FMSU"
  },
  {
    "code" : "88227764000165",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE TUPANCIRETA"
  },
  {
    "code" : "12207544000108",
    "display" : "MUNICIPIO DE JARAMATAIA"
  },
  {
    "code" : "07541279000160",
    "display" : "PREFEITURA MUNICIPAL DE JUCACS"
  },
  {
    "code" : "92969856000198",
    "display" : "UNIVERSIDADE FEDERAL DO RIO GRANDE DO SUL"
  },
  {
    "code" : "95640520000175",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BRASILANDIA DO SUL"
  },
  {
    "code" : "15845340000190",
    "display" : "MUNICIPIO DE ALVORADA DO OESTE"
  },
  {
    "code" : "17888082000155",
    "display" : "PREFEITURA MUNICIPAL DE CRISTAIS"
  },
  {
    "code" : "14147458000182",
    "display" : "CENTRO DE FISIOTERAPIA MUNICIPAL DE BARRO PRETO"
  },
  {
    "code" : "02070548000133",
    "display" : "MUNICIPIO DE GUARAI"
  },
  {
    "code" : "75771212000171",
    "display" : "MUNICIPIO DE RIO BOM"
  },
  {
    "code" : "10571561000102",
    "display" : "CLINICA MEDICA CARNOVALE E LIMA LTDA"
  },
  {
    "code" : "18283101000182",
    "display" : "PREFEITURA MUNICIPAL DE ITACARAMBI"
  },
  {
    "code" : "16886608000103",
    "display" : "MUNICIPIO DE CHAPADA DO NORTE"
  },
  {
    "code" : "01610503000141",
    "display" : "MUNICIPIO DE CAPIVARI DO SUL"
  },
  {
    "code" : "17909599000183",
    "display" : "PREFEITURA MUNICIPAL DE CABO VERDE"
  },
  {
    "code" : "91342667000128",
    "display" : "PREFEITURA MUNICIPAL DE PANTANO GRANDE"
  },
  {
    "code" : "14215818000136",
    "display" : "PREFEITURA MUNICIPAL DE CORONEL JOAO SA"
  },
  {
    "code" : "08085771000130",
    "display" : "MUNICIPIO DE UPANEMA"
  },
  {
    "code" : "01606852000190",
    "display" : "FUNDO MUN DE SAUDE BOCAINA DO SUL"
  },
  {
    "code" : "01558070000122",
    "display" : "MUNICIPIO DE TRIZIDELA DO VALE"
  },
  {
    "code" : "12227641000162",
    "display" : "MUNICIPIO DE BELEM"
  },
  {
    "code" : "34925198000136",
    "display" : "MUNICIPIO DE CUTIAS"
  },
  {
    "code" : "05631031000164",
    "display" : "MUNICIPIO DE SITIO NOVO"
  },
  {
    "code" : "32415283000129",
    "display" : "MUNICIPIO DE MIGUEL PEREIRA"
  },
  {
    "code" : "17980392000103",
    "display" : "PREFEITURA MUNICIPAL DE PIRACEMA"
  },
  {
    "code" : "18179226000167",
    "display" : "MUNICIPIO DE IPUIUNA"
  },
  {
    "code" : "08767154000115",
    "display" : "MUNICIPIO DE BREJO DO CRUZ"
  },
  {
    "code" : "01613028000167",
    "display" : "MUNICIPIO DE IRACEMA"
  },
  {
    "code" : "76247386000100",
    "display" : "MUNICIPIO DE MARIA HELENA"
  },
  {
    "code" : "08158198000148",
    "display" : "POLO DE ACADEMIA DE SAUDE DE VICOSA"
  },
  {
    "code" : "18414573000127",
    "display" : "MUNICIPIO DE ITAOBIM"
  },
  {
    "code" : "04056222000187",
    "display" : "MUNICIPIO DE NORMANDIA"
  },
  {
    "code" : "51722957000182",
    "display" : "AMICO SAUDE LTDA"
  },
  {
    "code" : "01612145000106",
    "display" : "PREFEITURA MUNICIPAL DE QUADRA"
  },
  {
    "code" : "11043981000170",
    "display" : "PREFEITURA MUNICIPAL DE ALAGOINHA"
  },
  {
    "code" : "90738196000109",
    "display" : "MUNICIPIO DE IJUI PODER EXECUTIVO"
  },
  {
    "code" : "87613089000140",
    "display" : "PSF 02 TENENTE PORTELA"
  },
  {
    "code" : "00005959000110",
    "display" : "PREFEITURA MUNICIPAL DE INDIARA"
  },
  {
    "code" : "80882095000153",
    "display" : "PREFEITURA MUNICIPAL DE SANTA TEREZA DO OESTE"
  },
  {
    "code" : "00766717000149",
    "display" : "PREFEITURA MUNICIPAL DE SITIO NOVO DO TOCANTINS"
  },
  {
    "code" : "03122557000193",
    "display" : "SMS GILBUES"
  },
  {
    "code" : "08349045000188",
    "display" : "PREFEITURA MUNICIPAL DE LUCRECIA"
  },
  {
    "code" : "08144982000105",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE PASSA E FICA RN"
  },
  {
    "code" : "13100680000167",
    "display" : "PREFEITURA MUNICIPAL DE PINHAO"
  },
  {
    "code" : "19718378000153",
    "display" : "PREFEITURA MUNICIPAL DE CATAS ALTAS DA NORUEGA"
  },
  {
    "code" : "29115466000114",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CONCEICAO DE MACABU"
  },
  {
    "code" : "29076130000866",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE VALENCA"
  },
  {
    "code" : "39485396000140",
    "display" : "MUNICIPIO DE JAPERI"
  },
  {
    "code" : "02934539000143",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE APERIBE"
  },
  {
    "code" : "18299537000160",
    "display" : "PREFEITURA MUNICIPAL DE ITAMBE DO MATO DENTRO"
  },
  {
    "code" : "19259951000108",
    "display" : "PREFEITURA MUNICIPAL DE CAPELA NOVA"
  },
  {
    "code" : "28561041002209",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BOM JARDIM"
  },
  {
    "code" : "01615124000144",
    "display" : "PREFEITURA MUNICIPAL DE GOVERNADOR NEWTON BELO"
  },
  {
    "code" : "06138150000142",
    "display" : "PREFEITURA MUNICIPAL DE GOVERNADOR ARCHER"
  },
  {
    "code" : "06314439000175",
    "display" : "PREFEITURA MUNICIPAL DE DUQUE BACELAR"
  },
  {
    "code" : "29114139000148",
    "display" : "MUNICIPIO DE SANTO ANTONIO DE PADUA"
  },
  {
    "code" : "29138286000409",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE NILOPOLIS"
  },
  {
    "code" : "29138286000158",
    "display" : "NILOPOLIS PREFEITURA"
  },
  {
    "code" : "00394429012389",
    "display" : "MINISTERIO DA AERONAUTICA VII COMAR"
  },
  {
    "code" : "18400945000166",
    "display" : "PREFEITURA MUNICIPAL DE RIO PIRACICABA"
  },
  {
    "code" : "16796575000100",
    "display" : "PREFEITURA MUNICIPAL DE ANTONIO DIAS"
  },
  {
    "code" : "18158642000189",
    "display" : "PREFEITURA MUNICIPAL DE IRAI DE MINAS"
  },
  {
    "code" : "01614685000129",
    "display" : "PREFEITURA MUNICIPAL DE VEREDINHA"
  },
  {
    "code" : "18428953000110",
    "display" : "PREFEITURA MUNICIPAL DE AGUA COMPRIDA"
  },
  {
    "code" : "18026005000159",
    "display" : "PREFEITURA MUNICIPAL DE SAPUCAI MIRIM"
  },
  {
    "code" : "41778556000190",
    "display" : "PREFEITURA MUNICIPAL SENADOR AMARAL"
  },
  {
    "code" : "18675942000135",
    "display" : "PREFEITURA MUNICIPAL DE SILVIANOPOLIS"
  },
  {
    "code" : "46172888000140",
    "display" : "PREFEITURA MUNICIPAL DE BARRA BONITA"
  },
  {
    "code" : "45623600000144",
    "display" : "PREFEITURA MUNICIPAL DE PINHALZINHO"
  },
  {
    "code" : "01613373000109",
    "display" : "PREFEITURA MUNCIPAL DE NOVO ORIENTE DE MINAS"
  },
  {
    "code" : "18404764000108",
    "display" : "PREFEITURA MUNICIPAL DE PADRE PARAISO"
  },
  {
    "code" : "18338160000100",
    "display" : "PREFEITURA MUNICIPAL DE GUARANI"
  },
  {
    "code" : "18307421000125",
    "display" : "PREFEITURA MUNICIPAL DE GONZAGA"
  },
  {
    "code" : "18085647000129",
    "display" : "PREFEITURA MUNICIPAL DE COROACI"
  },
  {
    "code" : "18348094000150",
    "display" : "PREFEITURA MUNICIPAL DE AIMORES"
  },
  {
    "code" : "01616271000139",
    "display" : "PREFEITURA MUNICIPAL DE ORIZANIA"
  },
  {
    "code" : "01640429000106",
    "display" : "PREFEITURA MUNICIPAL DE PEDRA BONITA"
  },
  {
    "code" : "18025932000154",
    "display" : "PREFEITURA MUNICIPAL DE GONCALVES"
  },
  {
    "code" : "18712133000156",
    "display" : "PREFEITURA MUNICIPAL DE HELIODORA"
  },
  {
    "code" : "18085563000195",
    "display" : "PREFEITURA MUNICIPAL DE AGUA BOA"
  },
  {
    "code" : "01613376000134",
    "display" : "PREFEITURA MUNICIPAL DE JENIPAPO DE MINAS"
  },
  {
    "code" : "10169852000160",
    "display" : "UNIMED DE BOA VISTA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "46137428000181",
    "display" : "PREFEITURA MUNICIPAL DE AREALVA"
  },
  {
    "code" : "76282680000145",
    "display" : "PREFEITURA MUNICIPAL DE MARIALVA"
  },
  {
    "code" : "75730994000109",
    "display" : "PREFEITURA MUNICIPAL DE NOVA ESPERANCA"
  },
  {
    "code" : "18313833000178",
    "display" : "PREFEITURA MUNICIPAL DE FLORESTAL"
  },
  {
    "code" : "18715474000185",
    "display" : "PREFEITURA MUNICIPAL DE IGARAPE"
  },
  {
    "code" : "09070400000148",
    "display" : "PREFEITURA MUNICIPAL DE BORBOREMA"
  },
  {
    "code" : "01067230000130",
    "display" : "PREFEITURA MUNICIPAL DE HIDROLINA"
  },
  {
    "code" : "01740505000155",
    "display" : "PREFEITURA MUNICIPAL DE DAMIANOPOLIS"
  },
  {
    "code" : "01067164000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE DAMOLANDIA"
  },
  {
    "code" : "24852618000148",
    "display" : "PREFEITURA MUNICIPAL EDEALINA GAB DO PREFEITO"
  },
  {
    "code" : "92868868000126",
    "display" : "PREFEITURA MUNICIPAL DE CAMPESTRE DA SERRA"
  },
  {
    "code" : "92868850000124",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DOS AUSENTES"
  },
  {
    "code" : "03414823000151",
    "display" : "OFTALMOCARE MEDICAL LTDA"
  },
  {
    "code" : "08241754000145",
    "display" : "SECRETARIA DE SAUDE PUBLICA"
  },
  {
    "code" : "60747318000162",
    "display" : "INSTITUTO DE ASSISTENCIA MEDICA DO SERVIDOR PUBLICO ESTADUAL"
  },
  {
    "code" : "46596318000188",
    "display" : "PREFEITURA MUNICIPAL DE GUARACI"
  },
  {
    "code" : "01610390000184",
    "display" : "PREFEITURA MUNICIPAL DE TAQUARAL"
  },
  {
    "code" : "45709896000110",
    "display" : "PREFEITURA MUNICIPAL DE TERRA ROXA"
  },
  {
    "code" : "31506306000148",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "29427465000105",
    "display" : "UNIVERSIDADE FEDERAL RURAL DO RIO DE JANEIRO"
  },
  {
    "code" : "28977742000190",
    "display" : "FUNDACAO CULTURAL DE CAMPOS"
  },
  {
    "code" : "28645760000680",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANTA MARIA MADALENA"
  },
  {
    "code" : "30417158000122",
    "display" : "MUNICIPIO DE ITALVA"
  },
  {
    "code" : "36292589000196",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "36288900000123",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE APERIBE"
  },
  {
    "code" : "28645760000175",
    "display" : "MUNICIPIO DE SANTA MARIA MADALENA"
  },
  {
    "code" : "04005179000120",
    "display" : "PREFEITURA MUNICIPAL DE FEIJO"
  },
  {
    "code" : "05178272000108",
    "display" : "PREFEITURA MUNICIPAL DE FARO"
  },
  {
    "code" : "06114631000118",
    "display" : "MUNICIPIO DE MATOES"
  },
  {
    "code" : "03576656000145",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE CANTAGALO"
  },
  {
    "code" : "07812241000184",
    "display" : "PREFEITURA MUNICIPAL DE CEDRO"
  },
  {
    "code" : "07189479000103",
    "display" : "SECRETARIA DE DESENVOLVI DE CIDADANIA SEGURANCA E TRANSPORT"
  },
  {
    "code" : "14147474000175",
    "display" : "MUNICIPIO DE COARACI"
  },
  {
    "code" : "10380608000142",
    "display" : "PREF MUN PARAIPABA"
  },
  {
    "code" : "11855524000180",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ITAGUAI FMSI"
  },
  {
    "code" : "18449157000164",
    "display" : "PREFEITURA MUNICIPAL DE PLANURA"
  },
  {
    "code" : "07520372000198",
    "display" : "PREFEITURA MUNICIPAL DE UMARI"
  },
  {
    "code" : "13824248000119",
    "display" : "MUNICIPIO DE TEODORO SAMPAIO"
  },
  {
    "code" : "27744143000164",
    "display" : "PREFEITURA MUNICIPAL DE RIO BANANAL"
  },
  {
    "code" : "46523130000100",
    "display" : "SAUDE IS"
  },
  {
    "code" : "46634481000198",
    "display" : "PREFEITURA MUNICIPAL DE PORTO FELIZ"
  },
  {
    "code" : "18409185000158",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE VIRGOLANDIA"
  },
  {
    "code" : "15023948000130",
    "display" : "PREFEITURA MUNICIPAL DE JAURU"
  },
  {
    "code" : "45298569000113",
    "display" : "PREFEITURA MUNICIPAL DE ALTINOPOLIS"
  },
  {
    "code" : "54953171000164",
    "display" : "CASA DE CARIDADE SAO JOSE"
  },
  {
    "code" : "08148421000176",
    "display" : "MUNICIPIO DE PAU DOS FERROS"
  },
  {
    "code" : "88771001000180",
    "display" : "PREFEITURA MUNICIPAL DE TRAMANDAI"
  },
  {
    "code" : "02684148000118",
    "display" : "CENTRO MEDICO TIMBO LTDA"
  },
  {
    "code" : "03716759000163",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CORDEIRO"
  },
  {
    "code" : "13751540000159",
    "display" : "MUNICIPIO DE MACARANI"
  },
  {
    "code" : "13880711000140",
    "display" : "FUNDO MUNICIPAL DE SAUDE FUNSAUDE"
  },
  {
    "code" : "06554026000168",
    "display" : "PREFEITURA MINICIPAL DE ARRAIAL"
  },
  {
    "code" : "06554075000109",
    "display" : "PM DE FRANCISCO AYRES"
  },
  {
    "code" : "06553747000153",
    "display" : "PM DE IPIRANGA DO PIAUI"
  },
  {
    "code" : "06554208000139",
    "display" : "PM DE JOAQUIM PIRES"
  },
  {
    "code" : "06554125000220",
    "display" : "SMS DE MANOEL EMIDIO"
  },
  {
    "code" : "13781828000176",
    "display" : "PREFEITURA MUNICIPAL DE IBITIARA"
  },
  {
    "code" : "00257265000170",
    "display" : "BIOTINS INSTITUTO TOCANTINENSE DE ANALISES CLINICA LTDA"
  },
  {
    "code" : "03759271000113",
    "display" : "MUNICIPIO DE ARAL MOREIRA"
  },
  {
    "code" : "29138336000105",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SAO JOAO DE MERITI"
  },
  {
    "code" : "23221351000128",
    "display" : "PREFEITURA MUNICIPAL DE CAETANOPOLIS"
  },
  {
    "code" : "19875020000134",
    "display" : "PREFEITURA MUNICIPAL DE TIMOTEO"
  },
  {
    "code" : "18286498000166",
    "display" : "FUNDACAO SAUDE DO MUNICIPIO DE UBERLANDIA FUNDASUS"
  },
  {
    "code" : "18296640000156",
    "display" : "PREFEITURA MUNICIPAL DE BIQUINHAS"
  },
  {
    "code" : "18116137000171",
    "display" : "PREFEITURA MUNICIPAL DE CORDISBURGO"
  },
  {
    "code" : "13824511000170",
    "display" : "FUNDO MUNICIPAL DE SAUDE FUMSAUDE"
  },
  {
    "code" : "32165706000280",
    "display" : "SMS SUMIDOURO"
  },
  {
    "code" : "18338178000102",
    "display" : "MUNICIPIO DE JUIZ DE FORA"
  },
  {
    "code" : "87531976000179",
    "display" : "PREFEITURA MUNICIPAL DE AGUDO"
  },
  {
    "code" : "88142302000145",
    "display" : "PREFEITURA MUNICIPAL DE CACAPAVA DO SUL"
  },
  {
    "code" : "46634606000180",
    "display" : "PREFEITURA MUNICIPAL DE LARANJAL PAULISTA"
  },
  {
    "code" : "82765488000102",
    "display" : "PREFEITURA MUNICIPAL DE TAIO"
  },
  {
    "code" : "82836057000190",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE GAROPABA"
  },
  {
    "code" : "82821216000182",
    "display" : "PREFEITURA MUNICIPAL DE GUARACIABA"
  },
  {
    "code" : "01612116000144",
    "display" : "MUNICIPIO DE CUNHATAI"
  },
  {
    "code" : "95990206000112",
    "display" : "PREFEITURA MUNICIPAL DE GUATAMBU"
  },
  {
    "code" : "82547274000160",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO SUL"
  },
  {
    "code" : "46634523000190",
    "display" : "PREFEITURA MUNICIPAL DE SAO MANUEL"
  },
  {
    "code" : "48717516000188",
    "display" : "UNIMED DE LORENA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "13809405000117",
    "display" : "MUNICIPIO DE RIBEIRA DO AMPARO"
  },
  {
    "code" : "10435056000122",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13982608000100",
    "display" : "PREFEITURA MUNICIPAL DE CANDIBA"
  },
  {
    "code" : "07443708000166",
    "display" : "PREFEITURA MUNICIPAL DE JAGUARIBE"
  },
  {
    "code" : "47563739000175",
    "display" : "PREFEITURA MUNICIPAL DE LORENA"
  },
  {
    "code" : "45122942000180",
    "display" : "PREFEITURA MUNICIPAL DE PINDORAMA"
  },
  {
    "code" : "46601944000115",
    "display" : "PREFEITURA MUNICIPAL DE TRES FRONTEIRAS"
  },
  {
    "code" : "45158193000141",
    "display" : "PREFEITURA MUNICIPAL DA ESTANCIA DE IBIRA"
  },
  {
    "code" : "46599270000161",
    "display" : "PREFEITURA MUNICIPAL DE SANTA ADELIA"
  },
  {
    "code" : "65712002000159",
    "display" : "PREFEITURA MUNICIPAL DE ASPASIA"
  },
  {
    "code" : "45135043000112",
    "display" : "PREFEITURA MUNICIPAL DE RUBINEIA"
  },
  {
    "code" : "45728326000178",
    "display" : "PREFEITURA MUNICIPAL DE GUAPIACU"
  },
  {
    "code" : "45159381000194",
    "display" : "PREFEITURA MUNICIPAL DE URUPES"
  },
  {
    "code" : "45111952000110",
    "display" : "PREFEITURA MUNICIPAL DE UCHOA"
  },
  {
    "code" : "45157104000142",
    "display" : "PREFEITURA MUNICIPAL DE TANABI"
  },
  {
    "code" : "45141132000171",
    "display" : "PREFEITURA MUNICIPAL DE JOSE BONIFACIO"
  },
  {
    "code" : "45162328000142",
    "display" : "PREFEITURA MUNICIPAL DE PONTES GESTAL"
  },
  {
    "code" : "12264222000109",
    "display" : "PREFEITURA MUNICIPAL DE SAO MIGUEL DOS CAMPOS"
  },
  {
    "code" : "13627997000156",
    "display" : "MUNICIPIO DE TANQUINHO"
  },
  {
    "code" : "57740490000180",
    "display" : "CONSAUDE"
  },
  {
    "code" : "46587275000174",
    "display" : "PREFEITURA MUNICIPAL DE SETE BARRAS"
  },
  {
    "code" : "13718176000125",
    "display" : "MUNICIPIO DE BOA VISTA DO TUPIM"
  },
  {
    "code" : "11368938000185",
    "display" : "PREFEITURA MUNICIPAL DE CORONEL MACEDO"
  },
  {
    "code" : "46634150000158",
    "display" : "PREFEITURA MUNICIPAL DE PARDINHO"
  },
  {
    "code" : "11128809000110",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE DUQUE DE CAXIAS"
  },
  {
    "code" : "02070563000181",
    "display" : "PREFEITURA MUNICIPAL DE DOIS IRMAOS DO TOCANTINS"
  },
  {
    "code" : "02133098000180",
    "display" : "PREFEITURA MUNICIPAL DE COUTO MAGALHAES"
  },
  {
    "code" : "84317205000195",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE RIO BRANCO"
  },
  {
    "code" : "46373445000118",
    "display" : "TAMBAU PREFEITURA"
  },
  {
    "code" : "13915665000177",
    "display" : "PREFEITURA MUNICIPAL DE CHORROCHO"
  },
  {
    "code" : "45739091000110",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO JARDIM"
  },
  {
    "code" : "45122603000102",
    "display" : "PREFEITURA DO MUNICIPIO DE CATANDUVA"
  },
  {
    "code" : "27167436000126",
    "display" : "PREFEITURA MUNICIPAL DE BOA ESPERANCA"
  },
  {
    "code" : "03214145000183",
    "display" : "PREFEITURA MUNICIPAL DE CACERES"
  },
  {
    "code" : "15023997000172",
    "display" : "PREFEITURA MUNICIPAL DE RIO BRANCO"
  },
  {
    "code" : "18650952000116",
    "display" : "PREFEITURA MUNICIPAL DE ESPINOSA"
  },
  {
    "code" : "18017400000175",
    "display" : "PREFEITURA MUNICIPAL DE ITACAMBIRA"
  },
  {
    "code" : "17694878000177",
    "display" : "PREFEITURA MUNICIPAL DE JOAQUIM FELICIO"
  },
  {
    "code" : "16928483000129",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DA PONTE"
  },
  {
    "code" : "21498274000122",
    "display" : "PREFEITURA MUNICIPAL DE CLARO DOS POCOES"
  },
  {
    "code" : "18017418000177",
    "display" : "PREFEITURA DE BOTUMIRIM"
  },
  {
    "code" : "01612499000150",
    "display" : "PREFEITURA MUNICIPAL DE NOVA PORTEIRINHA"
  },
  {
    "code" : "45301652000102",
    "display" : "PREFEITURA MUNICIPAL DE BRODOWSKI"
  },
  {
    "code" : "13347539000163",
    "display" : "PREFEITURA MUNICIPAL DE NORDESTINA"
  },
  {
    "code" : "13922588000182",
    "display" : "MUNICIPIO DE IBICOARA"
  },
  {
    "code" : "13866892000150",
    "display" : "MUNICIPIO DE CABACEIRAS DO PARAGUACU"
  },
  {
    "code" : "12130393000137",
    "display" : "PREFEITURA MUNICIPAL DE POJUCA"
  },
  {
    "code" : "13828496000138",
    "display" : "PREFEITURA MUNICIPAL DE GOVERNADOR MANGABEIRA"
  },
  {
    "code" : "13794912000124",
    "display" : "MUNICIPIO DE BAIXA GRANDE"
  },
  {
    "code" : "13894878000160",
    "display" : "PREFEITURA MUNICIPAL DE JEQUIE"
  },
  {
    "code" : "45685120000108",
    "display" : "PREFEITURA MUNICIPAL DE PARIQUERA ACU"
  },
  {
    "code" : "07802697000163",
    "display" : "ASSOC PROT MAT INF DE SENADOR POMPE"
  },
  {
    "code" : "45152782000112",
    "display" : "PREFEITURA MUNICIPAL DE ALTAIR"
  },
  {
    "code" : "18431155000148",
    "display" : "PREFEITURA MUNICIPAL DE MONTE ALEGRE DE MINAS"
  },
  {
    "code" : "29403763000165",
    "display" : "ASSOCIACAO FLUMINENSE DE EDUCACAO"
  },
  {
    "code" : "13798384000181",
    "display" : "MUNICIPIO DE IPUPIARA"
  },
  {
    "code" : "13922596000129",
    "display" : "MUNICIPIO DE IRAQUARA"
  },
  {
    "code" : "46638714000120",
    "display" : "SERVICO DE ASSISTENCIA ESPECIALIZADA EM DST HIV AIDS"
  },
  {
    "code" : "37344397000149",
    "display" : "PREFEITURA MUNICIPAL DE CARIRI DO TOCANTINS"
  },
  {
    "code" : "08738916000155",
    "display" : "PREFEITURA MUNICIPAL DE LIVRAMENTO PB"
  },
  {
    "code" : "84306588000104",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13906409000113",
    "display" : "MUNICIPIO DE ANAGE"
  },
  {
    "code" : "18243238000103",
    "display" : "PREFEITURA MUNICIPAL DE ALTEROSA"
  },
  {
    "code" : "87612990000105",
    "display" : "PREFEITURA MUNICIPAL DE CERRO LARGO"
  },
  {
    "code" : "92928845000160",
    "display" : "FUNDACAO UNIVERSIDADE DE CRUZ ALTA"
  },
  {
    "code" : "11455714000100",
    "display" : "MUNICIPIO DE SALOA"
  },
  {
    "code" : "16412025000132",
    "display" : "MUNICIPIO DE JUCURUCU"
  },
  {
    "code" : "21154174000189",
    "display" : "PREFEITURA MUNICIPAL DE CARBONITA"
  },
  {
    "code" : "13654439000180",
    "display" : "MUNICIPIO DE BREJOLANDIA"
  },
  {
    "code" : "92406263000113",
    "display" : "ACADEMIA DE SAUDE"
  },
  {
    "code" : "87612966000168",
    "display" : "PREFEITURA MUNICIPAL DE SAO NICOLAU"
  },
  {
    "code" : "04780953000170",
    "display" : "REFEITURA MUNICIPAL DE RONDON DO PARA"
  },
  {
    "code" : "05648696000180",
    "display" : "PREFEITURA MUNICIPAL DE ITAPECURU MIRIM"
  },
  {
    "code" : "06553895000178",
    "display" : "MUNICIPIO DE COCAL"
  },
  {
    "code" : "37465176000129",
    "display" : "PREFEITURA MUNICIPAL DE PLANALTO DA SERRA"
  },
  {
    "code" : "02306900000197",
    "display" : "PREFEITURA MUNICIPAL DE TAGUATINGA"
  },
  {
    "code" : "95587648000112",
    "display" : "PRONTO ATENDIMENTO MUNICIPAL SEVERINO DA ROSA"
  },
  {
    "code" : "07528292000189",
    "display" : "PREF M BEBERIBE"
  },
  {
    "code" : "87613170000120",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE BRAGA"
  },
  {
    "code" : "06080394000111",
    "display" : "PREFEITURA MUNICIPAL DE FORTALEZA DOS NOGUEIRAS"
  },
  {
    "code" : "06554158000190",
    "display" : "SMS DE FLORES DO PIAUI"
  },
  {
    "code" : "24365710000183",
    "display" : "UNIVERSIDADE FEDERAL DO RIO GRANDE DO NORTE"
  },
  {
    "code" : "18316281000151",
    "display" : "PREFEITURA MUNICIPAL DE URUCANIA"
  },
  {
    "code" : "22938732000160",
    "display" : "PREFEITURA MUNICIPAL DE CURIONOPOLIS"
  },
  {
    "code" : "25064015000144",
    "display" : "PREFEITURA MUNICIPAL DE MAURILANDIA DO TOCANTINS TO"
  },
  {
    "code" : "10132777000163",
    "display" : "MUNICIPIO DE CANHOTINHO"
  },
  {
    "code" : "44555027000116",
    "display" : "PREFEITURA MUNICIPAL DE PIRAJUI"
  },
  {
    "code" : "46522959000198",
    "display" : "MUNICIPIO DE MAUA"
  },
  {
    "code" : "14105712000180",
    "display" : "MUNICIPIO DE ARACATU"
  },
  {
    "code" : "17747932000103",
    "display" : "PREFEITURA MUNICIPAL EWBANCK DA CAMARA"
  },
  {
    "code" : "45368545000193",
    "display" : "PREFEITURA MUNICIPAL DE SANTA ROSA DE VITERBO"
  },
  {
    "code" : "72130818000130",
    "display" : "PREFEITURA MUNICIPAL DE TAQUARITINGA"
  },
  {
    "code" : "45160173000105",
    "display" : "MUNICIPIO DE AMERICO DE CAMPOS"
  },
  {
    "code" : "18602094000134",
    "display" : "PREFEITURA MUNICIPAL DE TIROS"
  },
  {
    "code" : "01593132000137",
    "display" : "MUNICIPIO DE JUPIA"
  },
  {
    "code" : "01614826000103",
    "display" : "PREFEITURA MUNICIPAL DE PAULISTANIA"
  },
  {
    "code" : "08546103000163",
    "display" : "MUNICIPIO DE BARAUNA"
  },
  {
    "code" : "13128897000185",
    "display" : "PREFEITURA MUNICIPAL DE RIACHUELO"
  },
  {
    "code" : "07438187000159",
    "display" : "POSTO DE SAUDE JARDIM DAS OLIVEIRAS"
  },
  {
    "code" : "07707094000182",
    "display" : "ACADEMIA DA SAUDE DE CARIDADE"
  },
  {
    "code" : "07623051000119",
    "display" : "CENTRO INTEGRADO"
  },
  {
    "code" : "75587204000170",
    "display" : "FARMACIA CENTRAL TERRA ROXA"
  },
  {
    "code" : "01612494000128",
    "display" : "MUNICIPIO SAO JOAO DA LAGOA"
  },
  {
    "code" : "46583654000196",
    "display" : "PREFEITURA DE MIRACATU"
  },
  {
    "code" : "12261228000114",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DA TAPERA"
  },
  {
    "code" : "06242846000114",
    "display" : "MUNICIPIO DE ARARI"
  },
  {
    "code" : "18307835000154",
    "display" : "PREFEITURA MUNICIPAL DE ITABIRITO"
  },
  {
    "code" : "04647079000106",
    "display" : "PREFEITURA MUNICIPAL DE UARINI"
  },
  {
    "code" : "44918928000125",
    "display" : "PREFEITURA MUNICIPAL DE PAULICEIA"
  },
  {
    "code" : "08874935000109",
    "display" : "MUNICIPIO DE SUME"
  },
  {
    "code" : "10358174000184",
    "display" : "PREFEITURA MUNICIPAL DE AFRANIO"
  },
  {
    "code" : "06157846000116",
    "display" : "PREFEITURA MUNICIPAL DE AMARANTE DO MARANHAO MA"
  },
  {
    "code" : "16298945000171",
    "display" : "MUNICIPIO DE NOVO TRIUNFO"
  },
  {
    "code" : "46634069000178",
    "display" : "FARMACIA PREFEITURA ARACOIABA DA SERRA"
  },
  {
    "code" : "06029524000191",
    "display" : "PREFEITURA MUNICIPAL DE PAULO RAMOS"
  },
  {
    "code" : "97320030000117",
    "display" : "MUNICIPIO DE SARANDI"
  },
  {
    "code" : "18313874000164",
    "display" : "VIGILANCIA SANITARIA DE PEQUI"
  },
  {
    "code" : "12248878000120",
    "display" : "MUNICIPIO DE NOVO LINO"
  },
  {
    "code" : "20356747000194",
    "display" : "PREFEITURA MUNICIPAL DE ENTRE RIOS DE MINAS"
  },
  {
    "code" : "18114280000124",
    "display" : "MUNICIPIO DE FARIA LEMOS"
  },
  {
    "code" : "13112511000147",
    "display" : "MUNICIPIO DE FEIRA NOVA"
  },
  {
    "code" : "95988309000148",
    "display" : "MUNICIPIO DE RIQUEZA"
  },
  {
    "code" : "01146604000103",
    "display" : "ITAPURANGA PREF MUN GABINETE DO PREFEITO"
  },
  {
    "code" : "14222277000173",
    "display" : "MUNICIPIO DE SERRA DOURADA"
  },
  {
    "code" : "95993093000109",
    "display" : "MUNICIPIO DE CORONEL MARTINS"
  },
  {
    "code" : "13230982000150",
    "display" : "MINICIPIO DE CAPIM GROSSO"
  },
  {
    "code" : "18128249000142",
    "display" : "ACADEMIA DA SAUDE DORES DO TURVO"
  },
  {
    "code" : "04205596000117",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA DO TRIVELATO"
  },
  {
    "code" : "37465408000149",
    "display" : "PREFEITURA MUNICIPAL DE LAMBARI DOESTE"
  },
  {
    "code" : "95991261000127",
    "display" : "PREFEITURA MUNICIPAL DE SAO CRISTOVAO DO SUL"
  },
  {
    "code" : "85997237000141",
    "display" : "MUNICIPIO DE SANTA CECILIA"
  },
  {
    "code" : "23006331000134",
    "display" : "PREFEITURA MUNICIPAL DE CAREIRO DA VARZEA"
  },
  {
    "code" : "08702573000179",
    "display" : "MUNICIPIO DE BOQUEIRAO"
  },
  {
    "code" : "06398150000181",
    "display" : "PREFEITURA MUNICIPAL DE SAO BENEDITO DO RIO PRETO"
  },
  {
    "code" : "28920304000196",
    "display" : "FUNDO MUNICPAL DE SAUDE"
  },
  {
    "code" : "06229397000174",
    "display" : "SEMUS DE SAMBAIBA"
  },
  {
    "code" : "03507498000171",
    "display" : "PREFEITURA MUNICIPAL DE ARIPUANA"
  },
  {
    "code" : "01609843000152",
    "display" : "PREFEITURA MUNICIPAL DE PONTA DO PARANA"
  },
  {
    "code" : "09145368000112",
    "display" : "MUNICIPIO DE AGUA BRANCA"
  },
  {
    "code" : "01613101000109",
    "display" : "MUNICIPIO DE SAO PEDRO DE ALCANTARA"
  },
  {
    "code" : "05191333000169",
    "display" : "MUNICIPIO DE IGARAPE MIRI"
  },
  {
    "code" : "02713524000155",
    "display" : "MUNICIPIO DE REDENCAO DO GURGUEIA SECRETARIA DE SAUDE"
  },
  {
    "code" : "13128798002228",
    "display" : "ESTADO DE SERGIPE"
  },
  {
    "code" : "39554605000160",
    "display" : "MUNICIPIO DE AREAL"
  },
  {
    "code" : "45290426000165",
    "display" : "MUNICIPIO DE PEDRA BELA"
  },
  {
    "code" : "83102368000198",
    "display" : "MUNICIPIO DE GUABIRUBA"
  },
  {
    "code" : "83102491000109",
    "display" : "MUNICIPIO DE SCHROEDER"
  },
  {
    "code" : "09148131000195",
    "display" : "MUNICIPIO DE MANAIRA"
  },
  {
    "code" : "09001744000103",
    "display" : "MUNICIPIO DE PUXINANA"
  },
  {
    "code" : "13896758000100",
    "display" : "MUNICIPIO DE VARZEA DA ROCA"
  },
  {
    "code" : "18457226000181",
    "display" : "PREFEITURA MUNICIPAL DE SANTA VITORIA"
  },
  {
    "code" : "05252526000182",
    "display" : "LABORATORIO DR GUSTAVO GOUVEA LTDA"
  },
  {
    "code" : "08867780000183",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "12251286000167",
    "display" : "PREFEITURA MUNICIPAL DE MARAVILHA"
  },
  {
    "code" : "18392522000141",
    "display" : "PREFEITURA MUNICIPAL DE LAJINHA"
  },
  {
    "code" : "01616854000160",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO VARGEM ALEGRE"
  },
  {
    "code" : "45353299000104",
    "display" : "PREFEITURA MUNICIPAL DE GUARA"
  },
  {
    "code" : "01559766000173",
    "display" : "PREFEITURA MUNICIPAL DE GAVIAO PEIXOTO"
  },
  {
    "code" : "46732442000123",
    "display" : "PREFEITURA DO MUNICIPIO DE DESCALVADO"
  },
  {
    "code" : "56991441000157",
    "display" : "AVON COSMETICO LTDA"
  },
  {
    "code" : "01614081000182",
    "display" : "MUNICIPIO DE AMAJARI"
  },
  {
    "code" : "07592298000115",
    "display" : "PREFEITURA MUNICIPAL DE PARACURU"
  },
  {
    "code" : "52879780000195",
    "display" : "PREFEITURA MUNICIPAL DE SEBASTIANOPOLIS DO SUL"
  },
  {
    "code" : "03507522000172",
    "display" : "PREFEITURA MUNICIPAL DE BARRA DO BUGRES"
  },
  {
    "code" : "04539279000137",
    "display" : "CIENTIFICALAB PRODUTOS LABORATORIAIS E SISTEMAS LTDA"
  },
  {
    "code" : "05282801000100",
    "display" : "PREFEITURA MUNICIPAL DE RIACHAO"
  },
  {
    "code" : "13682299000153",
    "display" : "MUNICIPIO DE PAU BRASIL"
  },
  {
    "code" : "45200029000155",
    "display" : "MUNICIPIO DE LAVRINHAS"
  },
  {
    "code" : "82951351000142",
    "display" : "SECRETARIA DE ESTADO DA ADMINISTRACAO"
  },
  {
    "code" : "94705936000161",
    "display" : "CLINICA AVANCADA DE SAUDE EMOCIONAL"
  },
  {
    "code" : "18641263000145",
    "display" : "UNIVERSIDADE FEDERAL DO OESTE DA BAHIA"
  },
  {
    "code" : "87613386000195",
    "display" : "MUNICIPIO DE MARIANO MORO"
  },
  {
    "code" : "01614517000133",
    "display" : "PREFEITURA MUNICIPAL DE NOVO MUNDO"
  },
  {
    "code" : "13654454000128",
    "display" : "MUNICIPIO DE FORMOSA DO RIO PRETO"
  },
  {
    "code" : "04767377000121",
    "display" : "CENTRO DE EPIDEMIOLOGIA"
  },
  {
    "code" : "92406453000130",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS DO SUL"
  },
  {
    "code" : "29615621000161",
    "display" : "MEDIC COTIA LTDA"
  },
  {
    "code" : "01616041000170",
    "display" : "PREFEITURA MUNICIPAL DE FEIRA NOVA DO MARANHAO"
  },
  {
    "code" : "46634259000195",
    "display" : "MUNICIPIO DE CAPAO BONITO"
  },
  {
    "code" : "01616420000160",
    "display" : "MUNICIPIO DE NOVORIZONTE"
  },
  {
    "code" : "18116145000118",
    "display" : "PREFEITURA MUNICIPAL DE FORTUNA DE MINAS"
  },
  {
    "code" : "65712077000130",
    "display" : "PREFEITURA MUNICIPAL DE PONTALINDA"
  },
  {
    "code" : "18062414000100",
    "display" : "PREFEITURA MUNICIPAL DE FUNILANDIA"
  },
  {
    "code" : "18457192000125",
    "display" : "ESCOLA MUNICIPAL JOSE MARTINS ALAMEU"
  },
  {
    "code" : "18457259000121",
    "display" : "PREFEITURA MUNICIPAL DE IPIACU"
  },
  {
    "code" : "01616741000164",
    "display" : "PREFEITURA MUNICIPAL DE TAPARUBA"
  },
  {
    "code" : "13714464000101",
    "display" : "PREFEITURA MUNICIPAL DE CANARANA"
  },
  {
    "code" : "01612396000190",
    "display" : "PREFEITURA MUNICIPAL DE SAO MIGUEL DE TOUROS"
  },
  {
    "code" : "08184434000109",
    "display" : "PREFEITURA MUNICIPAL DE MACAU"
  },
  {
    "code" : "00689359000118",
    "display" : "FUNDACAO ESTADUAL DE PRODUCAO E PESQUISA EM SAUDE FEPPS"
  },
  {
    "code" : "45781176000166",
    "display" : "PREFEITURA MUNICIPAL DE AMERICANA"
  },
  {
    "code" : "25042219000184",
    "display" : "PREFEITURA MUNICIPAL DE ALIANCA DO TOCANTINS"
  },
  {
    "code" : "00766691000139",
    "display" : "PREFEITURA MUNICIPAL DE NAZARE"
  },
  {
    "code" : "00001636000158",
    "display" : "PREFEITURA MUNICIPAL DE WANDERLANDIA"
  },
  {
    "code" : "37425451000180",
    "display" : "PREFEITURA MUNICIPAL DE ABREULANDIA"
  },
  {
    "code" : "46634622000172",
    "display" : "PREFEITURA MUNICIPAL DE PEREIRAS"
  },
  {
    "code" : "76950039000131",
    "display" : "PREFEITURA MUNICIPAL DE ENGENHEIRO BELTRAO"
  },
  {
    "code" : "01612269000191",
    "display" : "PREF MUNICIPAL ESPERANCA NOVA"
  },
  {
    "code" : "05370016000100",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "44440832000102",
    "display" : "PREFEITURA MUNICIPAL DE BRAUNA"
  },
  {
    "code" : "18295295000136",
    "display" : "PREFEITURA MUNICIPAL DE OURO PRETO"
  },
  {
    "code" : "23070659000110",
    "display" : "UNIVERSIDADE FEDERAL DE OURO PRETO"
  },
  {
    "code" : "02561143000106",
    "display" : "SMS SAO JOAO DA SERRA"
  },
  {
    "code" : "06554422000195",
    "display" : "PM DE NOSSA SENHORA DOS REMEDIOS"
  },
  {
    "code" : "02509009000158",
    "display" : "SMS E SANEAMENTO DE BOM PRINCIPIO"
  },
  {
    "code" : "01612560000160",
    "display" : "PREFEITURA MUNICIPAL DE BELEM DO PIAUI"
  },
  {
    "code" : "23500002000145",
    "display" : "SMS DE DOM INOCENCIO"
  },
  {
    "code" : "02544502000109",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E ACAO SOCIAL"
  },
  {
    "code" : "07963051000168",
    "display" : "PREFEITURA MUNICIPAL DE MARANGUAPE"
  },
  {
    "code" : "18029371000161",
    "display" : "PREFEITURA MUNICIPAL DE MADRE DE DEUS DE MINAS"
  },
  {
    "code" : "18557538000167",
    "display" : "PREFEITURA MUNICIPAL DE PRADOS"
  },
  {
    "code" : "09239144000170",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ICARAIMA"
  },
  {
    "code" : "18349944000134",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE RUBIM"
  },
  {
    "code" : "18347401000188",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SALTO DA DIVISA"
  },
  {
    "code" : "18349951000136",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANTO ANTONIO DO JACINTO"
  },
  {
    "code" : "18187815000197",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS DA PENHA"
  },
  {
    "code" : "17894031000136",
    "display" : "PREFEITURA MUNICIPAL DE CAPETINGA"
  },
  {
    "code" : "18125146000129",
    "display" : "MUNICIPIO DE BURITIS"
  },
  {
    "code" : "25648387000118",
    "display" : "UNIVERSIDADE FEDERAL DE UBERLANDIA"
  },
  {
    "code" : "25648387000207",
    "display" : "EMPRESA BRASILEIRA DE SERVICOS HOSPITALARES EBSERH"
  },
  {
    "code" : "01613858000194",
    "display" : "PREFEITURA MUNICIPAL DE SERRINHA DOS PINTOS"
  },
  {
    "code" : "77007474000190",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE PUBLICA DE PAULO FRONTIN"
  },
  {
    "code" : "08876104000176",
    "display" : "PREFEITURA MUNICIPAL DE PASSAGEM"
  },
  {
    "code" : "17877176000129",
    "display" : "PREFEITURA MUNICIPAL DE SAO BENTO ABADE"
  },
  {
    "code" : "18712158000150",
    "display" : "PREFEITURA MUNICIPAL DE SAO GONCALO DOM SAPUCAI"
  },
  {
    "code" : "76958966000106",
    "display" : "PREFEITURA MUNICIPAL DE ARAPONGAS"
  },
  {
    "code" : "17754136000190",
    "display" : "PREFEITURA MUNICIPAL DE DIAMANTINA"
  },
  {
    "code" : "01612967000197",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO REGIS"
  },
  {
    "code" : "01612770000158",
    "display" : "PREFEITURA MINICIPAL DE RIACHAO"
  },
  {
    "code" : "02930943000149",
    "display" : "SEC MUNIC DE SAUDE"
  },
  {
    "code" : "07903262000105",
    "display" : "SMS DE SAO FELIX DO PIAUI"
  },
  {
    "code" : "13808613000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CICERO DANTAS"
  },
  {
    "code" : "06447833000181",
    "display" : "PREFEITURA MUNICIPAL DE PIO XII"
  },
  {
    "code" : "06226583000150",
    "display" : "PREFEITURA DE SANTA HELENA"
  },
  {
    "code" : "37226644000102",
    "display" : "PREFEITURA MUNICIPAL NOVO HORIZONTE DO SUL"
  },
  {
    "code" : "46614400000198",
    "display" : "PREFEITURA MUNICIPAL DE CAJOBI"
  },
  {
    "code" : "46634119000117",
    "display" : "PREFEITURA MUNICIPAL DE CONCHAS"
  },
  {
    "code" : "03783859000102",
    "display" : "PREFEITURA MUNICIPAL DE JATEI"
  },
  {
    "code" : "07570518000100",
    "display" : "POSTO DE SAUDE MAE OTAVIA"
  },
  {
    "code" : "01612625000177",
    "display" : "PREFEITURA MUNICIPAL DE NOVA OLINDA DO MARANHAO"
  },
  {
    "code" : "20022992000165",
    "display" : "LABORATORIO DE PATOL E ANALISES CLINICAS CARLOS CHAGAS LTDA"
  },
  {
    "code" : "11722741000100",
    "display" : "FUNDACAO DE ATENDIMENTO SOCIO EDUCATIVO"
  },
  {
    "code" : "27082403000183",
    "display" : "PREFEITURA MUNICIPAL DE MUQUI"
  },
  {
    "code" : "01557530000106",
    "display" : "PREFEITURA MUNICIPAL DE NANTES"
  },
  {
    "code" : "46634457000159",
    "display" : "PREFEITURA MUNICIPAL DE PIEDADE"
  },
  {
    "code" : "75636530000120",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE VERE"
  },
  {
    "code" : "04158397000103",
    "display" : "ICF INSTITUTO CATARINENSE DE FISIOTERAPIA LTDA"
  },
  {
    "code" : "87613113000140",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "03286299000180",
    "display" : "FUNDACAO ULBRA"
  },
  {
    "code" : "01613745000199",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE SARNEY"
  },
  {
    "code" : "06113690000171",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS DO MARANHAO"
  },
  {
    "code" : "18409193000102",
    "display" : "PREFEITURA MUNICIPAL DE MARILAC"
  },
  {
    "code" : "46482832000192",
    "display" : "MUNICIPIO DE SAO SEBASTIAO"
  },
  {
    "code" : "04939756000151",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE MESQUITA"
  },
  {
    "code" : "01717105000129",
    "display" : "SMS DE PALMEIRAIS"
  },
  {
    "code" : "08142887000164",
    "display" : "MUNICIPIO DE LAGOA DANTA"
  },
  {
    "code" : "08739351000201",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MONTADAS"
  },
  {
    "code" : "08916785000159",
    "display" : "MUNICIPIO DE PITIMBU"
  },
  {
    "code" : "01505643000150",
    "display" : "MUNICIPIO DE CATALAO"
  },
  {
    "code" : "18303222000149",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO ITAMBE"
  },
  {
    "code" : "76205707000104",
    "display" : "PREFEITURA MUNICIPAL DE SALTO DO LONTRA"
  },
  {
    "code" : "00394544006701",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA MEDIO SOLIMOES"
  },
  {
    "code" : "41611856000180",
    "display" : "PREFEITURA MUNICIPAL DE PERI MIRIM"
  },
  {
    "code" : "04201372000137",
    "display" : "UNIMED BELEM COOPERATIVA TRABALHOS MEDICOS"
  },
  {
    "code" : "05257555000137",
    "display" : "PREFEITURA MUNICIPAL DE JURUTI"
  },
  {
    "code" : "18311043000153",
    "display" : "PREFEITURA MUNICIPAL DE BELA VISTA DE MINAS"
  },
  {
    "code" : "18468041000172",
    "display" : "MUNICIPIO DE CRUZEIRO DA FORTALEZA"
  },
  {
    "code" : "13844779000173",
    "display" : "GUARABIRA FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "18188227000178",
    "display" : "REDE FARMACIA DE MINAS"
  },
  {
    "code" : "52359692000162",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS DOS PERDOES"
  },
  {
    "code" : "03134974000156",
    "display" : "COMUNIDADE TERAPEUTICA LIBERDADE GUADALUPE ASSOCIACAO CT"
  },
  {
    "code" : "58194622000188",
    "display" : "SOCIEDADE PORTUGUESA DE BENEFICENCIA"
  },
  {
    "code" : "48628366000136",
    "display" : "UNIMED DE SBO E AMERICANA COOP DE TRABALHO MEDICO"
  },
  {
    "code" : "02460706000161",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE BELA VISTA DO PIAUI"
  },
  {
    "code" : "13670021000166",
    "display" : "PREFEITURA MUNICIPAL DE ABAIRA"
  },
  {
    "code" : "00634997000131",
    "display" : "SMSFMSPREFEITURA MUNICIPAL"
  },
  {
    "code" : "60840055003580",
    "display" : "FLEURY S A"
  },
  {
    "code" : "01611138000190",
    "display" : "PREFEITURA MUNICIPAL DE SANTA BARBARA DO MONTE VERDE"
  },
  {
    "code" : "11892333000199",
    "display" : "CENTRO ESPECIALIZADO EM REABILITACAO DE QUISSAMA"
  },
  {
    "code" : "25043571000134",
    "display" : "PREFEITURA MUNICIPAL DE MONTIVIDIU"
  },
  {
    "code" : "02852126000110",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "20126439000172",
    "display" : "PREFEITURA MUNICIPAL DE DIONISIO"
  },
  {
    "code" : "66232521000182",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO MANHUACU"
  },
  {
    "code" : "08865933000153",
    "display" : "MUNICIPIO DE JURIPIRANGA"
  },
  {
    "code" : "44649812010010",
    "display" : "INTERMEDICA SISTEMA DE SAUDE S A"
  },
  {
    "code" : "81044984000104",
    "display" : "PM DE NOVA LONDRINA"
  },
  {
    "code" : "91566844000150",
    "display" : "SECRETARIA MUNICIPAL DE GUABIJU"
  },
  {
    "code" : "90936956000192",
    "display" : "PREFEITURA MUNICIPAL DE ROLANTE"
  },
  {
    "code" : "22680672000128",
    "display" : "MUNICIPIO DE CORACAO DE JESUS"
  },
  {
    "code" : "01612528000184",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "82562893000123",
    "display" : "NASF CANELINHA"
  },
  {
    "code" : "46680518000114",
    "display" : "PREFEITURA MUNICIPAL DE APARECIDA"
  },
  {
    "code" : "87572046000163",
    "display" : "MUNICIPIO DE JAGUARI"
  },
  {
    "code" : "87490306000151",
    "display" : "PREFEITURA MUNICIPAL DE RESTINGA SECA"
  },
  {
    "code" : "01612752000176",
    "display" : "MUNICIPIO DE CURRAIS"
  },
  {
    "code" : "02320728000126",
    "display" : "SMS SAO JOAO DA CANABRAVA"
  },
  {
    "code" : "93235950000186",
    "display" : "PREFEITURA MUNICIPAL DE PARECI NOVO"
  },
  {
    "code" : "02433932000153",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "02601738000130",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DO ARAGUAIA E XINGU"
  },
  {
    "code" : "10840479000128",
    "display" : "R M DIAGNOSTICO LTDA"
  },
  {
    "code" : "25064049000139",
    "display" : "PREFEITURA MUNICIPAL DE PALMEIRANTE"
  },
  {
    "code" : "08742264000122",
    "display" : "PREFEITURA MUNICIPAL DE QUEIMADAS"
  },
  {
    "code" : "45701455000172",
    "display" : "MUNICIPIO DE SANTO ANTONIO DO PINHAL"
  },
  {
    "code" : "11239146000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE MUNICIPIO DE BRAGANEY"
  },
  {
    "code" : "11043182000102",
    "display" : "HEMOVIDA LABORATORIO DE ANALISES CLINICAS LTDA ME"
  },
  {
    "code" : "87612842000182",
    "display" : "POSTO DE SAUDE DA TIMBAUVA"
  },
  {
    "code" : "11202063000147",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ITABERABA"
  },
  {
    "code" : "05132436000158",
    "display" : "PREFEITURA MUNICIPAL DE PONTA DE PEDRAS"
  },
  {
    "code" : "01612635000102",
    "display" : "MUNICIPIO DE ASSUNCAO"
  },
  {
    "code" : "11383748000137",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ASSUNCAO"
  },
  {
    "code" : "18312967000174",
    "display" : "PREFEITURA MUNICIPAL DE CARMO DA MATA"
  },
  {
    "code" : "04477642000137",
    "display" : "PREFEITURA MUNICIPAL DE AUTAZES"
  },
  {
    "code" : "83211417000120",
    "display" : "PREFEITURA MUNICIPAL DE PALESTINA DO PARA"
  },
  {
    "code" : "05986427000124",
    "display" : "PREFEITURA MUNICIPAL DE MAZAGAO"
  },
  {
    "code" : "22681423000157",
    "display" : "MUNICIPIO DE FRANCISCO SA"
  },
  {
    "code" : "01612474000157",
    "display" : "MUNICIPIO DE SAO JOAO DO PACUI"
  },
  {
    "code" : "92406511000126",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO HERVAL"
  },
  {
    "code" : "15465016000147",
    "display" : "POLO BASE BODOQUENA"
  },
  {
    "code" : "44720530000180",
    "display" : "MUNICIPIO DE SANTA MARIA DA SERRA"
  },
  {
    "code" : "02401248000190",
    "display" : "PREFEITURA MUNICIPAL DE BABACULANDIA"
  },
  {
    "code" : "12342655000127",
    "display" : "MUNICIPIO DE PASSO DE CAMARAGIBE"
  },
  {
    "code" : "18128231000140",
    "display" : "PREFEITURA MUNICIPAL DE SENADOR FIRMINO"
  },
  {
    "code" : "91338558000137",
    "display" : "MUNICIPIO DE GLORINHA"
  },
  {
    "code" : "01561372000150",
    "display" : "MUNICIPIO DE SANTA RITA DO PARDO"
  },
  {
    "code" : "44543981000199",
    "display" : "PREFEITURA MUNICIPAL DE PALMITAL"
  },
  {
    "code" : "45331196000135",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DE POSSE"
  },
  {
    "code" : "08357675000102",
    "display" : "MUNICIPIO DE RAFAEL FERNANDES"
  },
  {
    "code" : "13828389000100",
    "display" : "MUNICIPIO DE SAO FELIX"
  },
  {
    "code" : "08629446000191",
    "display" : "PREFEITURA MUNICIPAL DE PORTO DE PEDRAS"
  },
  {
    "code" : "03008926000111",
    "display" : "CONSORCIO PUBLICO DA REGIAO NORTE DO ESPIRITO SANTO"
  },
  {
    "code" : "13715891000104",
    "display" : "MUNICIPIO DE IRECE"
  },
  {
    "code" : "13846753000164",
    "display" : "MUNICIPIO DE IBIRAPITANGA"
  },
  {
    "code" : "01594009000130",
    "display" : "MUNICIPIO DE BOM JESUS DO OESTE"
  },
  {
    "code" : "12200143000126",
    "display" : "MUNICIPIO DE ATALAIA"
  },
  {
    "code" : "17744558000184",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SILVEIRANIA"
  },
  {
    "code" : "78680337000265",
    "display" : "UNIVERSIDADE ESTADUAL DO OESTE DO PARANA"
  },
  {
    "code" : "63761936000155",
    "display" : "PREFEITURA MUNICIPAL DE ITAPUA DO OESTE"
  },
  {
    "code" : "88372883000101",
    "display" : "PREFEITURA MUNICIPAL DE PAROBE"
  },
  {
    "code" : "18668368000198",
    "display" : "PREFEITURA MUNICIPAL DE JURUAIA"
  },
  {
    "code" : "07540180000143",
    "display" : "PREF M CARIUS"
  },
  {
    "code" : "73834723000160",
    "display" : "US MEDICOS ASSOCIADOS LTDA"
  },
  {
    "code" : "13796016000102",
    "display" : "PREFEITURA MUNICIPAL DE TAPIRAMUTA"
  },
  {
    "code" : "08787236000121",
    "display" : "PREFEITURA MUNICIPAL DE SOLANEA"
  },
  {
    "code" : "00495095000161",
    "display" : "LABORATORIO DE ANALISES CLINICAS SANTA RITA LTDA"
  },
  {
    "code" : "01526726000125",
    "display" : "LABORATORIO DE ANALISES CLINICAS PRECISAO LTDA"
  },
  {
    "code" : "40593212000225",
    "display" : "SORRIDENTE CLINICA DE ODONTOLOGIA SOCIEDADE SIMPLES LTDA"
  },
  {
    "code" : "33000167000101",
    "display" : "PETROBRAS PETROLEO BRASILEIRO S A"
  },
  {
    "code" : "07891690000165",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO JAGUARIBE"
  },
  {
    "code" : "13913140000100",
    "display" : "MUNICIPIO DE SANTANA"
  },
  {
    "code" : "20920567000193",
    "display" : "PREFEITURA MUNICIPAL DE BAMBUI"
  },
  {
    "code" : "14197586000130",
    "display" : "MUNICIPIO DE JACOBINA"
  },
  {
    "code" : "11350659000194",
    "display" : "PREFEITURA MUNICIPAL DE TRIUNFO"
  },
  {
    "code" : "73227514000158",
    "display" : "VACINE LTDA"
  },
  {
    "code" : "29477973000106",
    "display" : "PRONTOLAB LABORATORIO DE ANALISES CLINICAS LTDA"
  },
  {
    "code" : "46465126000132",
    "display" : "PREFEITURA MUNICIPAL DE TUPI PAULISTA"
  },
  {
    "code" : "25086612000170",
    "display" : "PREFEITURA MUNICIPAL DE GOIANORTE"
  },
  {
    "code" : "80880107000100",
    "display" : "UNIDADE DA SAUDE DA MULHER E DA CRIANCA"
  },
  {
    "code" : "12242350000143",
    "display" : "PREFEITURA MUNICIPAL DE IGREJA NOVA"
  },
  {
    "code" : "82854670000130",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE XAXIM"
  },
  {
    "code" : "34593525000108",
    "display" : "PREFEITURA MUNICIPAL DE MEDICILANDIA"
  },
  {
    "code" : "08002180000152",
    "display" : "POSTO DE SAUDE DO FORMIGUEIRO"
  },
  {
    "code" : "18682930000138",
    "display" : "PREFEITURA MUNICIPAL DE ANDRELANDIA"
  },
  {
    "code" : "01613860000163",
    "display" : "MUNICIPIO DE ARACOIABA"
  },
  {
    "code" : "10620467000198",
    "display" : "DENT NOVE ASSISTENCIA ODONTOLOGICA LTDA"
  },
  {
    "code" : "01310499000104",
    "display" : "PREFEITURA MUNICIPAL DE CLAUDIA"
  },
  {
    "code" : "00766733000131",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO"
  },
  {
    "code" : "82844754000192",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE BOM JARDIM DA SERRA"
  },
  {
    "code" : "18312108000185",
    "display" : "PREFEITURA MUNICIPAL DE RIO ACIMA"
  },
  {
    "code" : "03501517000152",
    "display" : "PREFEITURA MINICIPAL DE CAMAPUA"
  },
  {
    "code" : "01613093000192",
    "display" : "PREFEITURA MUNICIPAL DE MONTE SANTO"
  },
  {
    "code" : "11294360000160",
    "display" : "PREFEITURA MUNICIPAL DE AMARAJI"
  },
  {
    "code" : "14147466000129",
    "display" : "MUNICIPIO DE ALMADINA"
  },
  {
    "code" : "13751821000101",
    "display" : "MAIQUINIQUE PREFEITURA GABINETE DO PREFEITO"
  },
  {
    "code" : "13752191000190",
    "display" : "MUNICIPIO DE POTIRAGUA"
  },
  {
    "code" : "43458116000181",
    "display" : "LABORATORIO DE ANALISES CLINICAS SANTA ELISA LTDA"
  },
  {
    "code" : "44872778000166",
    "display" : "PREFEITURA MUNICIPAL DE SANDOVALINA"
  },
  {
    "code" : "14221741000107",
    "display" : "MUNICIPIO DE CORRENTINA"
  },
  {
    "code" : "16416158000187",
    "display" : "MUNICIPIO DE IUIU"
  },
  {
    "code" : "18186056000148",
    "display" : "PREFEITURA MUNICIPAL DE JACUI"
  },
  {
    "code" : "45317955000105",
    "display" : "PREFEITURA MUNICIPAL DE ITIRAPUA"
  },
  {
    "code" : "46585964000140",
    "display" : "PREFEITURA MUNICIPAL DE JUQUIA"
  },
  {
    "code" : "23718356000160",
    "display" : "ASSISTENCIA FARAMCEUTICA"
  },
  {
    "code" : "01068030000100",
    "display" : "MUNICIPIO DE SILVANIA"
  },
  {
    "code" : "46137469000178",
    "display" : "PREFEITURA MUNICIPAL DE CABRALIA PAULISTA"
  },
  {
    "code" : "03137063000182",
    "display" : "SMS DE CORONEL JOSE DIAS"
  },
  {
    "code" : "02321909000177",
    "display" : "PREFEITURA MUNICIPAL DE MOIPORA"
  },
  {
    "code" : "01612693000136",
    "display" : "SECRETARIA MUN DE SAUDE E MEIO AMBIENTE DE SANTA INES PB"
  },
  {
    "code" : "01856042000191",
    "display" : "MUNICIPIO DE CRISTALANDIA DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "17884412000134",
    "display" : "MUNICIPIO DE ANDRADAS"
  },
  {
    "code" : "08184111000107",
    "display" : "MUNICIPIO DE ALTO DO RODRIGUES"
  },
  {
    "code" : "01825413000178",
    "display" : "MUNICIPIO DE PETROLINA DE GOIAS"
  },
  {
    "code" : "18557579000153",
    "display" : "MUNICIPIO DE TIRADENTES"
  },
  {
    "code" : "05849955000131",
    "display" : "MUNICIPIO DE ANAJAS"
  },
  {
    "code" : "02029957000196",
    "display" : "MUNICIPIO DE JOVIANIA"
  },
  {
    "code" : "76950021000130",
    "display" : "CENTRO DE ESPECIALIDADES DE FENIX"
  },
  {
    "code" : "04876447000180",
    "display" : "PREFEITURA MUNICIPAL DE PORTEL"
  },
  {
    "code" : "12464301000155",
    "display" : "PREF M TARRAFAS"
  },
  {
    "code" : "03576220000156",
    "display" : "MUNICIPIO DE BATAGUASSU"
  },
  {
    "code" : "16435547000150",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS"
  },
  {
    "code" : "88861430000149",
    "display" : "PREFEITURA MUNICIPAL DE CANGUCU"
  },
  {
    "code" : "78510112000180",
    "display" : "UNIDADE BASICA DE SAUDE LINDOIA DO SUL"
  },
  {
    "code" : "01485531000184",
    "display" : "MUNICIPIO DE OURO VERDE DE GOIAS"
  },
  {
    "code" : "00007914000184",
    "display" : "MUNICIPIO DE ARENOPOLIS"
  },
  {
    "code" : "01620744000171",
    "display" : "MUNICIPIO DE VERMELHO NOVO"
  },
  {
    "code" : "08811376000198",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "26873059000188",
    "display" : "PREFEITURA MUNICIPAL DE GUARAITA"
  },
  {
    "code" : "04056214000130",
    "display" : "MUNICIPIO DE BONFIM"
  },
  {
    "code" : "84722917000190",
    "display" : "PREFEITURA MUNICIPAL DE VALE DO ANARI"
  },
  {
    "code" : "67360438000151",
    "display" : "POLICLINICA"
  },
  {
    "code" : "08891830000168",
    "display" : "MUNICIPIO DE SERRA GRANDE"
  },
  {
    "code" : "12207429000133",
    "display" : "MUNICIPIO DE PORTO REAL DO COLEGIO"
  },
  {
    "code" : "37464161000146",
    "display" : "MUNICIPIO DE SANTO AFONSO"
  },
  {
    "code" : "05131180000407",
    "display" : "MUNICIPIO DE OBIDOS"
  },
  {
    "code" : "13634977000102",
    "display" : "MUNICIPIO DE BELMONTE"
  },
  {
    "code" : "08787012000110",
    "display" : "MUNICIPIO DE DUAS ESTRADAS"
  },
  {
    "code" : "67172437000183",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "07711666000105",
    "display" : "PREF M PALMACIA"
  },
  {
    "code" : "45127248000156",
    "display" : "MUNICIPIO DE PARAISO"
  },
  {
    "code" : "12332979000184",
    "display" : "MUNICIPIO DE SANTANA DO MUNDAU"
  },
  {
    "code" : "23515687000101",
    "display" : "PREFEITURA MUNICIPAL DE PIRANGA"
  },
  {
    "code" : "13647185000172",
    "display" : "MUNICIPIO DE INHAMBUPE"
  },
  {
    "code" : "18334276000171",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS DO GALHO"
  },
  {
    "code" : "20356762000132",
    "display" : "MUNICIPIO DE DESTERRO DE ENTRE RIOS"
  },
  {
    "code" : "34671057000134",
    "display" : "PREFEITURA MUNICIPAL DE AGUA AZUL DO NORTE"
  },
  {
    "code" : "11097367000191",
    "display" : "MUNICIPIO DE SALGADINHO"
  },
  {
    "code" : "75654574000182",
    "display" : "PREFEITURA MUNICIPAL DE IRATI"
  },
  {
    "code" : "22953681000145",
    "display" : "MUNICIPIO DE DOM ELISEU"
  },
  {
    "code" : "18192906000110",
    "display" : "MUNICIPIO DE PIRANGUINHO"
  },
  {
    "code" : "14217368000110",
    "display" : "MUNICIPIO DE SANTA BRIGIDA"
  },
  {
    "code" : "13915657000120",
    "display" : "PREFEITURA MUNICIPAL DE ABARE"
  },
  {
    "code" : "44518488000119",
    "display" : "PREFEITURA MUNICIPAL DE ALVARO DE CARVALHO"
  },
  {
    "code" : "41522103000107",
    "display" : "MUNICIPIO DE VARZEA BRANCA"
  },
  {
    "code" : "18602078000141",
    "display" : "MUNICIPIO DE LAGOA FORMOSA"
  },
  {
    "code" : "03741683000126",
    "display" : "PREFEITURA MUNICIPAL DE MUNDO NOVO"
  },
  {
    "code" : "87613477000120",
    "display" : "PREFEITURA MUNICIPAL DE ERECHIM"
  },
  {
    "code" : "13103684000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MACAMBIRA"
  },
  {
    "code" : "94068277000108",
    "display" : "FARMACIA MUNICIPAL DE SENTINELA DO SUL"
  },
  {
    "code" : "01710822000129",
    "display" : "MUNICIPIO DE WALL FERRAZ SECRETARIA DE SAUDE E ACAO COMUNI"
  },
  {
    "code" : "18836965000184",
    "display" : "CENTRO DE VIGILANCIA EPIDEMIOLOGICA E SANITARIA"
  },
  {
    "code" : "10114502000105",
    "display" : "CENTRO ESPECIALIZADO DE APOIO MULTIDISCIPLINAR"
  },
  {
    "code" : "87866745000116",
    "display" : "MUNICIPIO DE VACARIA"
  },
  {
    "code" : "44882074000174",
    "display" : "MUNICIPIO DE MONTE CASTELO"
  },
  {
    "code" : "13809041000175",
    "display" : "MUNICIIPIO DE JEREMOABO"
  },
  {
    "code" : "24977654000138",
    "display" : "PREFEITURA MUNICIPAL DE ARENAPOLIS"
  },
  {
    "code" : "00766709000100",
    "display" : "LABORATORIO DE SAUDE PUBLICA DE FILADELFIA"
  },
  {
    "code" : "45786159000111",
    "display" : "MUNICIPIO DE IRACEMAPOLIS"
  },
  {
    "code" : "13096029000160",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CRISTINAPOLIS"
  },
  {
    "code" : "92403583000110",
    "display" : "MUNICIPIO DE VISTA ALEGRE"
  },
  {
    "code" : "08742439000100",
    "display" : "MUNICIPIO DE SAO SEBASTIAO DE LAGOA DE ROCA"
  },
  {
    "code" : "18083055000178",
    "display" : "MUNICIPIIO DE SOBRALIA"
  },
  {
    "code" : "07733256000157",
    "display" : "PREFEITURA MUNICIPAL DE SOLONOPOLE"
  },
  {
    "code" : "02676035000170",
    "display" : "CENTRAL MUNICIPAL DE REDE DE FRIOS"
  },
  {
    "code" : "03825278000196",
    "display" : "SMS DE PIO IX"
  },
  {
    "code" : "01612834000110",
    "display" : "PREFEITURA MUNICIPAL DE GOV NUNES FREIRE"
  },
  {
    "code" : "07782840000100",
    "display" : "PREFEITURA MUNICIPAL DE MORADA NOVA"
  },
  {
    "code" : "07756646000142",
    "display" : "PREF M REDENCAO"
  },
  {
    "code" : "17877200000120",
    "display" : "PREFEITURA MUNICIPAL DE LAMBARI"
  },
  {
    "code" : "16234429000183",
    "display" : "PREFEITURA MUNICIPAL DE ITABELA"
  },
  {
    "code" : "18094821000108",
    "display" : "MUNICIPIO DE DORES DE CAMPOS"
  },
  {
    "code" : "85507267000122",
    "display" : "CLINICA DE PSICOLOGIA E PSIQUIATRIA AFETIVA LTDA"
  },
  {
    "code" : "76247337000160",
    "display" : "MUNICIPIO DE ICARAIMA"
  },
  {
    "code" : "17694852000129",
    "display" : "PREFEITURA MUNICIPAL DE BUENOPOLIS"
  },
  {
    "code" : "01613394000116",
    "display" : "PREFEITURA MUNICIPAL DE FRANCISCOPOLIS"
  },
  {
    "code" : "18241745000108",
    "display" : "PREFEITURA MUNICIPAL DE PASSOS"
  },
  {
    "code" : "17694886000113",
    "display" : "PREFEITURA MUNICIPAL DE SANTO HIPOLITO"
  },
  {
    "code" : "18338269000148",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA DE JACUTINGA"
  },
  {
    "code" : "18295287000190",
    "display" : "PREFEITURA MUNICIPAL DE ACAIACA"
  },
  {
    "code" : "66229634000129",
    "display" : "PREFEITURA MUNICIPAL DE SANTA BARBARA DO LESTE"
  },
  {
    "code" : "18241349000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO DO PARAISO"
  },
  {
    "code" : "01874555000125",
    "display" : "ORION PARTICIPACOES E ADMINISTRACAO LTDA"
  },
  {
    "code" : "18318618000160",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DA PRATA"
  },
  {
    "code" : "13634969000166",
    "display" : "PREFEITURA MUNICIPAL DE ITAGIMIRIM"
  },
  {
    "code" : "18413179000174",
    "display" : "PREFEITURA MUNICIPAL DE ITUETA"
  },
  {
    "code" : "01613072000177",
    "display" : "PREFEITURA MUNICIPAL DE JOSE RAYDAN"
  },
  {
    "code" : "18241372000175",
    "display" : "PREFEITURA MUNICIPAL DE MONTE SANTO DE MINAS"
  },
  {
    "code" : "18134056000102",
    "display" : "PREFEITURA MUNICIPAL DE TEIXEIRAS"
  },
  {
    "code" : "92411172000176",
    "display" : "POLO ACADEMIA SAUDE DE NOVO TIRADENTES"
  },
  {
    "code" : "95949806000137",
    "display" : "PREFEITURA MUNICIPAL DE CALMON"
  },
  {
    "code" : "13985869000184",
    "display" : "CONSORCIO INTERMUN DE SAUDE DA MACRO REGIAO DO SUL DE MINAS"
  },
  {
    "code" : "01611828000149",
    "display" : "POLICLINICA NOVA RAMADA"
  },
  {
    "code" : "05055009000113",
    "display" : "PREFEITURA MUNICIPAL DE BELEM"
  },
  {
    "code" : "82939430000138",
    "display" : "MUNICIPIO DE HERVAL DOESTE"
  },
  {
    "code" : "14042659000115",
    "display" : "MUNICIPIO DE IPIRA"
  },
  {
    "code" : "78497492000160",
    "display" : "NUCLEO DE APOIO A SAUDE DA FAMILIA"
  },
  {
    "code" : "92406099000144",
    "display" : "PREFEITURA MUNICIPAL DE CAMARGO"
  },
  {
    "code" : "18414607000183",
    "display" : "MUNICIPIO DE MEDINA"
  },
  {
    "code" : "13104757000177",
    "display" : "MUNICIPIO DE MALHADOR"
  },
  {
    "code" : "10287373000149",
    "display" : "PREFEITURA MUNICIPAL DE BETANIA"
  },
  {
    "code" : "83021816000129",
    "display" : "MUNICIPIO DE CAXAMBU DO SUL"
  },
  {
    "code" : "46137485000160",
    "display" : "MUNICIPIO DE DUARTINA"
  },
  {
    "code" : "18128256000144",
    "display" : "FARMACIA DE MINAS DE RODEIRO"
  },
  {
    "code" : "12259040000131",
    "display" : "MUNICIPIO DE POCO DAS TRINCHEIRAS"
  },
  {
    "code" : "95585477000192",
    "display" : "PREFEITURA MUNICIPAL DE SAUDADE DO IGUACU"
  },
  {
    "code" : "04312401000138",
    "display" : "SECRETARIA DE ESTADO DE JUSTICA DIREITOS HUMANOS E CIDADANIA"
  },
  {
    "code" : "65708760000101",
    "display" : "PREFEITURA MUNICIPAL DE ZACARIAS"
  },
  {
    "code" : "01612328000121",
    "display" : "PREFEITURA MUNICIPAL DE CENTRO DO GUILHERME"
  },
  {
    "code" : "91566869000153",
    "display" : "MUNICIPIO DE VILA FLORES"
  },
  {
    "code" : "95719449000110",
    "display" : "MUNICIPIO DE ENTRE RIOS DO OESTE"
  },
  {
    "code" : "04213671000191",
    "display" : "PREFEITURA MUNCIPAL DE PINTO BANDEIRA"
  },
  {
    "code" : "63787071000104",
    "display" : "MUNICIPIO DE MIRANTE DA SERRA"
  },
  {
    "code" : "18313866000118",
    "display" : "PREFEITURA MUNICIPAL DE PAPAGAIOS"
  },
  {
    "code" : "01612478000135",
    "display" : "PREFEITURA DE PATIS"
  },
  {
    "code" : "05990445000180",
    "display" : "PREFEITURA MUNICIPAL DE OIAPOQUE"
  },
  {
    "code" : "12227971000158",
    "display" : "PREFEITURA MUNICIPAL DE CACIMBINHAS"
  },
  {
    "code" : "13896725000151",
    "display" : "MUNICIPIO DE PINTADAS"
  },
  {
    "code" : "03155900000104",
    "display" : "MUNICIPIO DE CAARAPO"
  },
  {
    "code" : "04199966000150",
    "display" : "PREFEITURA MUNICIPAL DE NOVO SANTO ANTONIO"
  },
  {
    "code" : "02834429000100",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE JULIO BORGES"
  },
  {
    "code" : "01612580000130",
    "display" : "SMS JOAO COSTA"
  },
  {
    "code" : "01966908000117",
    "display" : "MUNICIPIO DE LAGOA DO BARRO DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "01920440000120",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PADRE MARCOS"
  },
  {
    "code" : "11552755000115",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE CRATO"
  },
  {
    "code" : "07683188000169",
    "display" : "PREFEITURA MUNICIPAL DE IRAUCUBA"
  },
  {
    "code" : "07598675000123",
    "display" : "PREFEITURA MUNICIPAL DE MORAUJO"
  },
  {
    "code" : "08162687000173",
    "display" : "MUNICIPIO DE GOIANINHA"
  },
  {
    "code" : "01612289000162",
    "display" : "PREFEITURA MUNICIPAL DE FLORIANO PEIXOTO"
  },
  {
    "code" : "02879138000138",
    "display" : "PREFEITURA MUNICIPAL DE JANDAIA"
  },
  {
    "code" : "12409570000119",
    "display" : "PREFEITURA MUNICIPAL DE UIRAMUTA"
  },
  {
    "code" : "05425871000413",
    "display" : "BAIAO PREFEITURA"
  },
  {
    "code" : "06554810000508",
    "display" : "SMS DE SAO PEDRO DO PIAUI"
  },
  {
    "code" : "08929648000159",
    "display" : "PREFEITURA MUNICPAL DE CACIMBA DE DENTRO"
  },
  {
    "code" : "95992020000100",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE MACIEIRA"
  },
  {
    "code" : "49520133000188",
    "display" : "PREFEITURA MUNICIPAL DE INDIANA"
  },
  {
    "code" : "06554166000560",
    "display" : "MUNICIPIO DE RIO GRANDE DO PIAUI"
  },
  {
    "code" : "87613162000183",
    "display" : "MUNICIPIO DE CAMPO NOVO"
  },
  {
    "code" : "18313841000114",
    "display" : "ACADEMIA DA SAUDE MARAVILHAS MG"
  },
  {
    "code" : "18363952000135",
    "display" : "PREFEITURA MUNICIPAL DE MOEDA"
  },
  {
    "code" : "06553887000555",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "18675967000139",
    "display" : "PREFEITURA MUNICIPAL DE CONGONHAL"
  },
  {
    "code" : "02470172000154",
    "display" : "MUNICIPIO DE BOCAINA SECRETARIA DE SAUDE"
  },
  {
    "code" : "13913348000111",
    "display" : "MUNICIPIO DE CAEM"
  },
  {
    "code" : "07744303000168",
    "display" : "CENTRAL MUNICIPAL REDE DE FRIO DE QUIXERAMOBIM"
  },
  {
    "code" : "24862864000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO MIGUEL DO PASSA QUATRO"
  },
  {
    "code" : "08358046000199",
    "display" : "MUNICIPIO DE SEVERIANO MELO"
  },
  {
    "code" : "08364655000150",
    "display" : "MUNICIPIO DE RIACHUELO"
  },
  {
    "code" : "13040233000160",
    "display" : "MUNICIPIO DE SAUBARA"
  },
  {
    "code" : "38515573000120",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DO PARAISO"
  },
  {
    "code" : "02445565000108",
    "display" : "MUNICIPIO DE FRANCISCO AYRES SECRETARIA DE SAUDE"
  },
  {
    "code" : "01614283000124",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "01612483000148",
    "display" : "PREFEITURA MUNICIPAL DE FRUTA DE LEITE"
  },
  {
    "code" : "16131088000110",
    "display" : "PREFEITURA MUNICIPAL DE ARACAS"
  },
  {
    "code" : "01343086000118",
    "display" : "MUNICIPIO DE SERRANOPOLIS"
  },
  {
    "code" : "01612885000142",
    "display" : "PREFEITURA MUNICIPAL DE VARGEM GRANDE DO RIO PARDO"
  },
  {
    "code" : "92324706000127",
    "display" : "PREFEITURA MUNICIPAL DE ELDORADO DO SUL"
  },
  {
    "code" : "18715490000178",
    "display" : "MUNICIPIO DE IBIRITE"
  },
  {
    "code" : "45135530000185",
    "display" : "PREFEITURA MUNICIPAL DE SANTA ALBERTINA"
  },
  {
    "code" : "16870974000166",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO MONTE"
  },
  {
    "code" : "44660603000195",
    "display" : "MUNICIPIO DE IPEUNA"
  },
  {
    "code" : "01613168000135",
    "display" : "MUNICIPIO DE APARECIDA"
  },
  {
    "code" : "13676986000166",
    "display" : "MUNICIPIO DE IBIASSUCE"
  },
  {
    "code" : "23563448000119",
    "display" : "PREFEITURA MUNICIPAL DE PINDORETAMA"
  },
  {
    "code" : "45148699000170",
    "display" : "MUNICIPIO DE ONDA VERDE"
  },
  {
    "code" : "01738772000198",
    "display" : "MUNICIPIO DE CAVALCANTE"
  },
  {
    "code" : "00098095000128",
    "display" : "PREFEITURA MUNICIPAL DE NOVA GLORIA"
  },
  {
    "code" : "27749779000107",
    "display" : "MARCIO VIANA ME"
  },
  {
    "code" : "03265143000113",
    "display" : "SMS DE CANAVIEIRA"
  },
  {
    "code" : "02667961000180",
    "display" : "SMS DE COIVARAS"
  },
  {
    "code" : "03118011000169",
    "display" : "CENTRO DE SAUDE JOAQUIM FERREIRA SOBRINHO"
  },
  {
    "code" : "02800976000174",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "00703455000173",
    "display" : "SMS DE CASTELO DO PI"
  },
  {
    "code" : "94707627000120",
    "display" : "PREFEITURA MUNICIPAL DE MORRO REUTER"
  },
  {
    "code" : "01612565000192",
    "display" : "PREFEITURA MUNICIPAL DE BARRA DALCANTARA"
  },
  {
    "code" : "01875923000150",
    "display" : "SMS DE BURITI DOS MONTES"
  },
  {
    "code" : "13763735000119",
    "display" : "MUNICIPIO DE ITAQUARA"
  },
  {
    "code" : "59167593000128",
    "display" : "INSTITUTO DE RADIOLOGIA SAO BERNARDO LTDA EPP"
  },
  {
    "code" : "11340821000193",
    "display" : "PREFEITURA MUNICIPAL DE PARNARAMA"
  },
  {
    "code" : "86552809000141",
    "display" : "INSTITUTO DE ENSINO E ASSISTENCIA SOCIAL"
  },
  {
    "code" : "14217335000170",
    "display" : "PREFEITURA MUNICIPAL DE GLORIA"
  },
  {
    "code" : "18244335000110",
    "display" : "SANTO ANTONIO DO AMPARO PREFEITURA"
  },
  {
    "code" : "13798574000107",
    "display" : "MUNICIPIO DE MORPARA"
  },
  {
    "code" : "29138344001034",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PETROPOLIS"
  },
  {
    "code" : "08354896000119",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO VELHO"
  },
  {
    "code" : "04657785000120",
    "display" : "CLINICA DE FRATURAS DE MONGAGUA SC LTDA"
  },
  {
    "code" : "23444672000191",
    "display" : "PREFEITURA MUNICIPAL DE BANABUIU"
  },
  {
    "code" : "33644360000185",
    "display" : "SINDICATO DOS EMPREGADOS NO COMERCIO DO RIO DE JANEIRO"
  },
  {
    "code" : "07416704000199",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "67995027000132",
    "display" : "PREFEITURA MUNICIPAL DE HORTOLANDIA"
  },
  {
    "code" : "52030830000165",
    "display" : "FUNDACAO PRO SANGUE HEMOCENTRO DE SAO PAULO"
  },
  {
    "code" : "06021810000100",
    "display" : "PREFEITURA MUNICIPAL DE LAGO DA PEDRA"
  },
  {
    "code" : "14145791000152",
    "display" : "PREFEITURA MUNICIPAL DE CONCORDIA DO PARA"
  },
  {
    "code" : "10508935000137",
    "display" : "PREF M MADALENA"
  },
  {
    "code" : "06748297000154",
    "display" : "PREF M ARNEIROZ"
  },
  {
    "code" : "10462349000107",
    "display" : "PREFEITURA MUNICIPAL DE CROATA"
  },
  {
    "code" : "07126998000114",
    "display" : "SISTEMA DE SAUDE VICENTINA MARGARIDA NASEAU"
  },
  {
    "code" : "12464491000100",
    "display" : "PREF M SALITRE"
  },
  {
    "code" : "04249257000132",
    "display" : "FUNDO MUNICIPAL DE SAUDE SANTO ANTONIO DE PADUA"
  },
  {
    "code" : "14833578000133",
    "display" : "LIMPACLIN LAB DE IMUNOLOGIA E PATOLOGIA CLINICA LTDA"
  },
  {
    "code" : "46439683000189",
    "display" : "PREFEITURA MUNICIPAL DE AGUAS DE LINDOIA"
  },
  {
    "code" : "02072483000165",
    "display" : "ASSOCIACAO PROHOPE APOIO A CRIANCA COM CANCER"
  },
  {
    "code" : "05183827000100",
    "display" : "PREFEITURA MUNICIPAL DE PORTO DE MOZ"
  },
  {
    "code" : "08357626000161",
    "display" : "MUNICIPIO DE AGUA NOVA"
  },
  {
    "code" : "01612509000158",
    "display" : "PREFEITURA MUNICIPAL DE SARZEDO"
  },
  {
    "code" : "13906151000155",
    "display" : "PREFEITURA MUNICIPAL DE ICHU"
  },
  {
    "code" : "18317685000160",
    "display" : "PREFEITURA MUNICIPAL DE BARAO DE COCAIS"
  },
  {
    "code" : "08004061000139",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "00394544012787",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "11361260000109",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE COARACI"
  },
  {
    "code" : "08362915000159",
    "display" : "PREFEITURA MUNICIPAL DE VERA CRUZ"
  },
  {
    "code" : "21228432000124",
    "display" : "LABORATORIO SAO SEBASTIAO LTDA"
  },
  {
    "code" : "18239608000139",
    "display" : "PREFEITURA MUNICIPAL DE ILICINEA"
  },
  {
    "code" : "18186718000180",
    "display" : "PREFEITURA MUNICIPAL DE ITANHANDU"
  },
  {
    "code" : "34393942000107",
    "display" : "JONELY MARCIA ENGELHARDT MARIM E CIA LTDA"
  },
  {
    "code" : "49556863000139",
    "display" : "PREFEITURA MUNICIPAL DE IPUA"
  },
  {
    "code" : "11555139000118",
    "display" : "FMS FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "08701708000181",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BARRA DE SAO MIGUEL"
  },
  {
    "code" : "13648043000120",
    "display" : "FUNDO MUNICIPAL DE SAUDE FUMSAUDE DO MUNICIPIO DE OURICANGAS"
  },
  {
    "code" : "25105222000108",
    "display" : "MUNICIPIO DE SAO JOAO DA PARAUNA"
  },
  {
    "code" : "79430682000122",
    "display" : "FARMACIA E DROGARIA NISSEI S A"
  },
  {
    "code" : "13225131000119",
    "display" : "MUNICIPIO DE TANQUE NOVO"
  },
  {
    "code" : "91103093000135",
    "display" : "AMBULATORIO ESPECIALIZADO EM SAUDE MENTAL AMENT"
  },
  {
    "code" : "78198975000163",
    "display" : "MUNICIPIO DE GOIOERE"
  },
  {
    "code" : "23951916000122",
    "display" : "FUNDACAO DE ENSINO SUPERIOR DO VALE DO SAPUCAI"
  },
  {
    "code" : "87590998000100",
    "display" : "PREFEITURA MUNICIPAL DE ARROIO DO TIGRE"
  },
  {
    "code" : "83102855000150",
    "display" : "FARMACIA MUNICIPAL DE NAVEGANTES"
  },
  {
    "code" : "06554935000104",
    "display" : "MUNICIPIO DE MIGUEL LEAO"
  },
  {
    "code" : "13810312000102",
    "display" : "LABORATORIO DE PROTESES DE TUCANO"
  },
  {
    "code" : "26130617000115",
    "display" : "MUNICIPIO DE ALFREDO VASCONCELOS"
  },
  {
    "code" : "34925214000190",
    "display" : "PREFEITURA DE ITAUBAL"
  },
  {
    "code" : "00145789000179",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CAMPINACU"
  },
  {
    "code" : "02388030000142",
    "display" : "SMS DE LUIS CORREIA FUNDACAO NACIONAL DE SAUDE"
  },
  {
    "code" : "33261694000170",
    "display" : "MUNICIPIO DE TAIPAS DO TOCANTINS"
  },
  {
    "code" : "16417800000142",
    "display" : "CENTRAL DE ABASTECIMENTO FARMACEUTICO DE MATINA"
  },
  {
    "code" : "76247345000106",
    "display" : "MUNICIPIO DE TAPEJARA"
  },
  {
    "code" : "18243246000150",
    "display" : "MUNICIPIO DE AREADO"
  },
  {
    "code" : "10517878000152",
    "display" : "MUNICIPIO DE TURURU"
  },
  {
    "code" : "19843891000176",
    "display" : "FUNDACAO DE SAUDE PUBLICA DE SAO SEBASTIAO O S"
  },
  {
    "code" : "87612933000118",
    "display" : "PREFEITURA MUNICIPAL DE ALPESTRE"
  },
  {
    "code" : "04876397000130",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE GURUPA"
  },
  {
    "code" : "01181585000156",
    "display" : "MUNICIPIO DE PIRES DO RIO"
  },
  {
    "code" : "45355575000165",
    "display" : "PREFEITURA MUNICIPAL DE IBATE"
  },
  {
    "code" : "46523148000101",
    "display" : "PREFEITURA MUNICIPAL DE EMBU GUACU"
  },
  {
    "code" : "37421146000110",
    "display" : "MUNICIPIO DE RECURSOLANDIA"
  },
  {
    "code" : "04272670000118",
    "display" : "PREFEITURA MUNICIPAL DE SAO GABRIEL DA CACHOEIRA"
  },
  {
    "code" : "03543303000149",
    "display" : "PREFEITURA MUNICIPAL DE TESOURO"
  },
  {
    "code" : "15024011000189",
    "display" : "MUNICIPIO DE SALTO DO CEU"
  },
  {
    "code" : "95422911000113",
    "display" : "PREFEITURA MUNICIPAL DE DOUTOR ULYSSES"
  },
  {
    "code" : "01740448000104",
    "display" : "MUNICIPIO DE IACIARA"
  },
  {
    "code" : "18008862000126",
    "display" : "PREFEITURA MUNICIPAL DE BAEPENDI"
  },
  {
    "code" : "01613309000110",
    "display" : "MUNICIPIO DE CAPINZAL DO NORTE"
  },
  {
    "code" : "22981427000150",
    "display" : "PREFEITURA MUNICIPAL DE PACAJA"
  },
  {
    "code" : "01612674000100",
    "display" : "PREFEITURA MUNICIPAL DE BREJETUBA"
  },
  {
    "code" : "01614539000101",
    "display" : "PREFEITURA MUNICIPAL DE GAUCHA DO NORTE"
  },
  {
    "code" : "90544511000167",
    "display" : "CENTRO DE REFERENCIA DE ASSISTENCIA SOCIAL"
  },
  {
    "code" : "45660610000150",
    "display" : "MUNICIPIO DE GENERAL SALGADO"
  },
  {
    "code" : "17754193000179",
    "display" : "MUNICIPIO DE DATAS"
  },
  {
    "code" : "06933519000109",
    "display" : "PREFEITURA MUNICIPAL DE LIMA CAMPOS"
  },
  {
    "code" : "03370251000156",
    "display" : "PREFEITURA MUNICIPAL DE ITIQUIRA"
  },
  {
    "code" : "76105642000117",
    "display" : "MUNICIPIO DE ADRIANOPOLIS"
  },
  {
    "code" : "01067156000152",
    "display" : "PREFEITURA MUNICIPAL DE CRISTALANDIA"
  },
  {
    "code" : "01850545000150",
    "display" : "MUNICIPIO DE SAO LUIS DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "88601943000110",
    "display" : "MUNICIPIO DE DOM FELICIANO"
  },
  {
    "code" : "76291418000167",
    "display" : "PREFEITURA MUNICIPAL DE SANTA FE"
  },
  {
    "code" : "08168478000137",
    "display" : "MUNICIPIO DE SENADOR GEROGINO AVELINO"
  },
  {
    "code" : "01612382000177",
    "display" : "PREFEITURA MUNICIPAL DE TENENTE LAURENTINO CRUZ"
  },
  {
    "code" : "18308734000106",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO DO OESTE"
  },
  {
    "code" : "76105659000174",
    "display" : "MUNICIPIO DE ALMIRANTE TAMANDARE"
  },
  {
    "code" : "01743335000162",
    "display" : "MUNICIPIO DE POSSE"
  },
  {
    "code" : "14147912000103",
    "display" : "MUNICIPIO DE SANTA CRUZ DA VITORIA"
  },
  {
    "code" : "71203715000190",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE CIS CIRCUITO DAS AGUAS"
  },
  {
    "code" : "46231890000143",
    "display" : "MUNICIPIO DE SANTA CRUZ DO RIO PARDO"
  },
  {
    "code" : "04045993000179",
    "display" : "POLO ACADEMIA DA SAUDE"
  },
  {
    "code" : "95993077000116",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "92000215000120",
    "display" : "PREFEITURA MUNICIPAL DE SEGREDO"
  },
  {
    "code" : "28645794000160",
    "display" : "PREFEITURA MUNICIPAL DE CANTAGALO"
  },
  {
    "code" : "05835939000190",
    "display" : "PREFEITURA MUNICIPAL DE COLARES"
  },
  {
    "code" : "01612667000108",
    "display" : "PREFEITURA MUNICIPAL DE FERNANDO FALCAO"
  },
  {
    "code" : "27167451000174",
    "display" : "MUNICIPIO DE ITAGUACU"
  },
  {
    "code" : "76105626000124",
    "display" : "MUNICIPIO CERRO AZUL"
  },
  {
    "code" : "08924813000180",
    "display" : "FARMACIA BASICA DO MUNICIPIO DE LUCENA"
  },
  {
    "code" : "17706813000102",
    "display" : "PM DE ITAMARATI DE MINAS"
  },
  {
    "code" : "44229821000170",
    "display" : "PREFEITURA MUNICIPAL DE JARDINOPOLIS"
  },
  {
    "code" : "04495644000159",
    "display" : "PREFEITURA MUNICIPAL DE ITAPIRANGA"
  },
  {
    "code" : "44518496000165",
    "display" : "PREFEITURA MUNICIPAL DE JULIO MESQUITA"
  },
  {
    "code" : "92122720000148",
    "display" : "MUNICIPIO DE CAPELA DE SANTANA"
  },
  {
    "code" : "17888108000165",
    "display" : "PREFEITURA MUNICIPAL DE AGUANIL"
  },
  {
    "code" : "47346275000145",
    "display" : "CCZ CENTRO DE CONTROLE DE ZOONOSES DE CLEMENTINA"
  },
  {
    "code" : "01612339000101",
    "display" : "PREFEITURA MUNICIPAL DE AGUA DOCE DO MARANHAO"
  },
  {
    "code" : "01164946000156",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "84306463000176",
    "display" : "PREFEITURA MUNICIPAL DE MARECHAL THAUMATURGO"
  },
  {
    "code" : "04876470000174",
    "display" : "PREFEITURA MUNICIPAL DE MELGACO"
  },
  {
    "code" : "18338244000144",
    "display" : "PREFEITURA MUNICIPAL DE RIO NOVO"
  },
  {
    "code" : "14126254000165",
    "display" : "MUNICIPIO DE CARDEAL DA SILVA"
  },
  {
    "code" : "15845365000194",
    "display" : "PREFEITURA MUNICIPAL DE SANTA LUZIA D OESTE"
  },
  {
    "code" : "18244087000108",
    "display" : "CENTRO DE REFERENCIA DA MULHER TEREZINHA MENDONCA LASMAR"
  },
  {
    "code" : "91551762000131",
    "display" : "PREFEITURA MUNICIPAL DE MANOEL VIANA"
  },
  {
    "code" : "69977817000110",
    "display" : "CORPO DE BOMBEIROS MILITAR"
  },
  {
    "code" : "18094755000168",
    "display" : "PREFEITURA MUNICIPAL DE BARROSO"
  },
  {
    "code" : "01612887000131",
    "display" : "PREFEITURA MUNICIPAL DE LUISLANDIA"
  },
  {
    "code" : "54279674000104",
    "display" : "MUNICIPIO DE PIQUEROBI"
  },
  {
    "code" : "04100020000195",
    "display" : "MUNICIPIO DE COSTA MARQUES"
  },
  {
    "code" : "07539273000158",
    "display" : "PREF M VARZEA ALEGRE"
  },
  {
    "code" : "10191799000102",
    "display" : "MUNICIPIO DE CUPIRA"
  },
  {
    "code" : "04214401000103",
    "display" : "PREFEITURA MUNICIPAL DE FORQUETINHA"
  },
  {
    "code" : "46634275000188",
    "display" : "PREFEITURA MUNICIPAL DE GUAPIARA"
  },
  {
    "code" : "88199971000153",
    "display" : "MUNICIPIO DE TRES COROAS"
  },
  {
    "code" : "93235968000188",
    "display" : "POLO DE ACADEMIA DE SAUDE"
  },
  {
    "code" : "08739930000173",
    "display" : "MUNICIPIO DE NOVA PALMEIRA"
  },
  {
    "code" : "17702507000190",
    "display" : "PREFEITURA MUNICIPAL DE ASTOLFO DUTRA"
  },
  {
    "code" : "08157810000168",
    "display" : "PREFEITURA MUNICIPAL DE TABOLEIRO GRANDE"
  },
  {
    "code" : "13835558000139",
    "display" : "MUNICIPIO DE BIRITINGA"
  },
  {
    "code" : "02087211000139",
    "display" : "PREFEITURA MUNICIPAL DE XAMBIOA"
  },
  {
    "code" : "03403896000148",
    "display" : "PREFEITURA MUNICIPAL DE GUIA LOPES DA LAGUNA"
  },
  {
    "code" : "17694860000175",
    "display" : "CENTRO DE FISIOTERAPIA JOSE CESAR IRENO"
  },
  {
    "code" : "26753129000164",
    "display" : "PREFEITURA MUNICIPAL DE MATEIROS"
  },
  {
    "code" : "65712580000195",
    "display" : "PREFEITURA MUNICIPAL DE MARAPOAMA"
  },
  {
    "code" : "04542916000124",
    "display" : "PREFEITURA MUNICIPAL DE AVEIRO"
  },
  {
    "code" : "18239616000185",
    "display" : "PREFEITURA MUNICIPAL DE GUAPE"
  },
  {
    "code" : "93235943000184",
    "display" : "MUNICIPIO DE MARATA"
  },
  {
    "code" : "92410521000135",
    "display" : "MUNICIPIO NOVO BARREIRO ACADEMIA"
  },
  {
    "code" : "01612325000198",
    "display" : "PREFEITURA MUNICIPAL DE RAPOSA"
  },
  {
    "code" : "10120962000138",
    "display" : "MUNICIPIO DE BARRA DE GUABIRABA"
  },
  {
    "code" : "13099205000118",
    "display" : "PREFEITURA MUNICIPAL DE TOMAR DO GERU"
  },
  {
    "code" : "88587183000134",
    "display" : "CLINICA DAS ESPECIALIDADES DE CARLOS BARBOSA"
  },
  {
    "code" : "18316273000105",
    "display" : "MUNICIPIO DE SANTA CRUZ DO ESCALVADO"
  },
  {
    "code" : "05105168000185",
    "display" : "PREFEITURA MUNICIPAL DE LIMOEIRO DO AJURU"
  },
  {
    "code" : "08096604000195",
    "display" : "PREFEITURA MUNICIPAL DE JARDIM DE PIRANHAS"
  },
  {
    "code" : "12369880000157",
    "display" : "PREFEITURA MUNICIPAL DE PAO DE ACUCAR"
  },
  {
    "code" : "07609621000116",
    "display" : "PREF M LAVRAS DA MANGABEIRA"
  },
  {
    "code" : "89708051000186",
    "display" : "HOSPITAL MUNICIPAL BOM PASTOR"
  },
  {
    "code" : "04530101000125",
    "display" : "MUNICIPIO DE FONTE BOA"
  },
  {
    "code" : "91110296000159",
    "display" : "MUNICIPIO DE NOVA ROMA DO SUL"
  },
  {
    "code" : "01612628000100",
    "display" : "MUNICIPIO DE SAO JOAO DO SOTER"
  },
  {
    "code" : "18592162000121",
    "display" : "PREFEITURA MUNICIPAL DE ESTRELA DO SUL"
  },
  {
    "code" : "08196941000154",
    "display" : "PREFEITURA MUNICIPAL DE MONTE DAS GAMELEIRAS"
  },
  {
    "code" : "20347225000126",
    "display" : "CENTRO DE REFERENCIA DO COVID 19"
  },
  {
    "code" : "51405231000116",
    "display" : "PREFEITURA MUNICIPAL DE MARIAPOLIS"
  },
  {
    "code" : "21988778000120",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01215474000113",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ARAGOIANIA"
  },
  {
    "code" : "87613139000199",
    "display" : "MUNICIPIO DE HUMAITA"
  },
  {
    "code" : "13753959000140",
    "display" : "MUNICIPIO DE ITAMARI"
  },
  {
    "code" : "09074113000106",
    "display" : "MUNICIPIO DE PRATA"
  },
  {
    "code" : "18244319000128",
    "display" : "MUNICIPIO DE INGAI"
  },
  {
    "code" : "83000323000102",
    "display" : "MUNICIPIO DE MORRO DA FUMACA"
  },
  {
    "code" : "18404897000184",
    "display" : "MUNICIPIO DE BERTOPOLIS"
  },
  {
    "code" : "95719472000105",
    "display" : "MUNICIPIO DE PATO BRAGADO"
  },
  {
    "code" : "87612750000100",
    "display" : "ACADEMIA DE SAUDE JOSE ALDAIR CAMINI DAIO"
  },
  {
    "code" : "08357618000115",
    "display" : "MUNICIPIO DE MARCELINO VIEIRA"
  },
  {
    "code" : "06096853000155",
    "display" : "PREFEITURA MUNICIPAL DE ALDEIAS ALTAS"
  },
  {
    "code" : "10141489000175",
    "display" : "MUNICIPIO DE JUREMA"
  },
  {
    "code" : "10280055000156",
    "display" : "POLICLINICA DE SAO JOSE DO BELMONTE"
  },
  {
    "code" : "29128741002005",
    "display" : "MUNICIPIO DE CARMO"
  },
  {
    "code" : "18449140000107",
    "display" : "MUNICIPIO DE FRONTEIRA"
  },
  {
    "code" : "11286382000188",
    "display" : "MUNICIPIO DE ITAIBA"
  },
  {
    "code" : "08789737000147",
    "display" : "MUNICIPIO DE SERRA DA RAIZ"
  },
  {
    "code" : "46634325000127",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "27165695000118",
    "display" : "MUNICIPIO DE PIUMA"
  },
  {
    "code" : "18159905000174",
    "display" : "PREFEITURA MUNICIPAL DE NOVA PONTE"
  },
  {
    "code" : "43465459000173",
    "display" : "MUNICIPIO DE AMPARO"
  },
  {
    "code" : "65711723000144",
    "display" : "MUNICIPIO DE ELISIARIO"
  },
  {
    "code" : "01613129000138",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS DAS DORES"
  },
  {
    "code" : "18244392000108",
    "display" : "PRFEITURA MUNICIPAL DE ITUMIRIM"
  },
  {
    "code" : "28614865000167",
    "display" : "MUNICIPIO DE CORDEIRO"
  },
  {
    "code" : "01612821000141",
    "display" : "MUNICIPO DE CRIXAS DO TOCANTINS"
  },
  {
    "code" : "82837741000196",
    "display" : "PREFEITURA MUNICIPAL DE MELEIRO"
  },
  {
    "code" : "04502571000185",
    "display" : "PREFEITURA MUNICIPAL DE URUCURITUBA"
  },
  {
    "code" : "08782146000148",
    "display" : "MUNICIPIO DE DONA INES"
  },
  {
    "code" : "01612636000157",
    "display" : "PREFEITURA MUNICIPAL DE DAMIAO"
  },
  {
    "code" : "01612690000100",
    "display" : "PREFEITURA MUNICIPAL DE SAO BENTINHO"
  },
  {
    "code" : "37623485000180",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DE GOIAS"
  },
  {
    "code" : "08366696000186",
    "display" : "ACADEMIA DE SAUDE IGARAPE DA FORTALEZA"
  },
  {
    "code" : "76105550000137",
    "display" : "PREFEITURA MUNICIPAL DE MANDIRITUBA"
  },
  {
    "code" : "44925691000100",
    "display" : "PREFEITURA MUNICIPAL DE FLORIDA PAULISTA"
  },
  {
    "code" : "01612485000137",
    "display" : "PREFEITURA MUNICIPAL DE JUVENILIA"
  },
  {
    "code" : "00394544005578",
    "display" : "DISTRITO ESPECIAL DE SAUDE INDIGENA DE MANAUS"
  },
  {
    "code" : "20433216000158",
    "display" : "UNIDADE MOVEL USB 002"
  },
  {
    "code" : "16925208000151",
    "display" : "MUNICIPIO DE RIACHO DOS MACHADOS"
  },
  {
    "code" : "06116743000108",
    "display" : "PREFEITURA MUNICIPAL DE BREJO"
  },
  {
    "code" : "44882637000124",
    "display" : "PREFEITURA MUNICIPAL DE OURO VERDE"
  },
  {
    "code" : "76309806000128",
    "display" : "PREFEITURA DO MUNICIPIO DE CIANORTE"
  },
  {
    "code" : "76972074000151",
    "display" : "MUNICIPIO DE LOANDA"
  },
  {
    "code" : "01302728000130",
    "display" : "PREFEITURA MUNICIPAL DE CUMARI"
  },
  {
    "code" : "12517793000108",
    "display" : "UNIVERSIDADE ESTADUAL DE CIENCIAS DA SAUDE DE ALAGOAS"
  },
  {
    "code" : "88370879000104",
    "display" : "FARMACIA DE MEDICAMENTOS ESPECIAIS"
  },
  {
    "code" : "77902914000172",
    "display" : "UNIVERSIDADE ESTADUAL DO CENTRO OESTE"
  },
  {
    "code" : "14814139000183",
    "display" : "FUNDACAO ESTATAL DE ATENCAO A SAUDE DE CURITIBA FEAS"
  },
  {
    "code" : "01562914000109",
    "display" : "PREFEITURA MUNICIPAL DE PAULINO NEVES"
  },
  {
    "code" : "71989685000199",
    "display" : "PREFEITURA MUNICIPAL DE TABATINGA SP"
  },
  {
    "code" : "45709920000111",
    "display" : "CENTRO DE ATENDIMENTO PARA O ENFRENTAMENTO DA COVID 19"
  },
  {
    "code" : "06626253000151",
    "display" : "EMPREENDIMENTOS PAGUE MENOS S A"
  },
  {
    "code" : "88138292000174",
    "display" : "PREFEITURA MUNICIPAL DE ROSARIO DO SUL"
  },
  {
    "code" : "76279959000170",
    "display" : "ADMINISTACAO PUBLICA"
  },
  {
    "code" : "78196755000109",
    "display" : "MUNICIPIO DE JURANDA"
  },
  {
    "code" : "10166817000198",
    "display" : "MUNICIPIO DE NAZARE DA MATA"
  },
  {
    "code" : "04407831000133",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13693379000104",
    "display" : "MUNICIPIO DE ELISIO MEDRADO"
  },
  {
    "code" : "46634531000137",
    "display" : "MUNICIPIO DE IBIUNA"
  },
  {
    "code" : "22812242000112",
    "display" : "MUNICIPIO DE GUAJARA"
  },
  {
    "code" : "53300356000107",
    "display" : "MUNICIPIO DE OSVALDO CRUZ"
  },
  {
    "code" : "76020460000143",
    "display" : "PREFEITURA MUNICIPAL DE ANTONIO OLINTO"
  },
  {
    "code" : "80881915000192",
    "display" : "PREFEITURA MUNICIPAL DE LINDOESTE"
  },
  {
    "code" : "08308470000129",
    "display" : "PREFEITURA MUNICIPAL DE SAO VICENTE"
  },
  {
    "code" : "02186336000116",
    "display" : "MUNICIPIO DE APORE"
  },
  {
    "code" : "01181239000178",
    "display" : "PREFEITURA MUNICIPAL DE PALMELO"
  },
  {
    "code" : "24859316000100",
    "display" : "PREFEITURA MUNICIPAL DE APARECIDA DO RIO DOCE"
  },
  {
    "code" : "01105626000125",
    "display" : "PREFEITURA MUNICIPAL DE NEROPOLIS"
  },
  {
    "code" : "26923755000151",
    "display" : "FUNDO MUNICIPAL DE SAUDE INACIOLANDIA"
  },
  {
    "code" : "02264166000140",
    "display" : "PREFEITURA MUNICIPAL DE SANTA BARBARA DE GOIAS"
  },
  {
    "code" : "24857096000177",
    "display" : "MUNICIPIO DE BONFINOPOLIS"
  },
  {
    "code" : "00167437000114",
    "display" : "PREFEITURA MUNICIPAL SAUDE ITAUCU"
  },
  {
    "code" : "92406495000171",
    "display" : "PREFEITURA MUNICIPAL DE AGUA SANTA"
  },
  {
    "code" : "87873279000104",
    "display" : "ASSOCIACAO VERANENSE DE ASSISTENCIA EM SAUDE"
  },
  {
    "code" : "92406057000103",
    "display" : "PREFEITURA MUNICIPAL DE ALTO ALEGRE"
  },
  {
    "code" : "92406164000131",
    "display" : "PREFEITURA MUNICIPAL DE CAMPOS BORGES"
  },
  {
    "code" : "88202437000159",
    "display" : "PREFEITURA MUNICIPAL DE CIRIACO"
  },
  {
    "code" : "87613618000105",
    "display" : "PREFEITURA MUNICIPAL DE BARRACAO"
  },
  {
    "code" : "87613600000103",
    "display" : "PREFEITURA MUNICIPAL DE CACIQUE DOBLE"
  },
  {
    "code" : "04215782000137",
    "display" : "PREFEITURA MUNICIPAL DE ALMIRANTE TAMANDARE"
  },
  {
    "code" : "87596623000157",
    "display" : "PREFEITURA MUNICIPAL DE CASCA"
  },
  {
    "code" : "15024037000127",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO RIO CLARO"
  },
  {
    "code" : "08281643000162",
    "display" : "FUNDO MUNICIPAL DE SAUDE SEMUS"
  },
  {
    "code" : "61369047000111",
    "display" : "BANCO DE SANGUE DE SAO PAULO E SERV HEMOTERAPIA SC LTDA"
  },
  {
    "code" : "12333738000150",
    "display" : "PREFEITURA MUNICIPAL DE CAJUEIRO"
  },
  {
    "code" : "35025022000190",
    "display" : "CORPO DE BOMBEIROS MILITAR DO ESTADO DO CEARA"
  },
  {
    "code" : "06747463000106",
    "display" : "FUNDACAO ANTONIA MARIA DA CONCEICAO"
  },
  {
    "code" : "76659820000151",
    "display" : "APC PUCPR CAMPUS CURITIBA"
  },
  {
    "code" : "34925222000137",
    "display" : "PREFEITURA MUNICIPAL DE PRACUUBA"
  },
  {
    "code" : "52942380000187",
    "display" : "PREFEITURA MUNCIPAL DE MONTE AZUL PAULISTA"
  },
  {
    "code" : "48031918000124",
    "display" : "UNIVERSIDADE ESTADUAL PAULISTA UNESP"
  },
  {
    "code" : "00401471000101",
    "display" : "EXAME LABORATORIOS DE PATOLOGIA CLINICA SC LTDA CEIL"
  },
  {
    "code" : "33540014000157",
    "display" : "UNIVERSIDADE DO ESTADO DO RIO DE JANEIRO"
  },
  {
    "code" : "34023077000107",
    "display" : "UNIVERSIDADE DO ESTADO DO RIO DE JANEIRO"
  },
  {
    "code" : "45678000000183",
    "display" : "PREFEITURA MUNICIPAL DE LINDOIA"
  },
  {
    "code" : "14349740000142",
    "display" : "SANTA CASA DE MISERICORDIA DE ITABUNA"
  },
  {
    "code" : "13812144000194",
    "display" : "MUNICIPIO DE CANAPOLIS"
  },
  {
    "code" : "13114533000146",
    "display" : "PREFEITURA MUNICIPAL DE SAO MIGUEL DO ALEIXO"
  },
  {
    "code" : "79151312000156",
    "display" : "UNIVERSIDADE ESTADUAL DE MARINGA"
  },
  {
    "code" : "15023989000126",
    "display" : "PREFEITURA MUNICIPAL DE PONTES E LACERDA"
  },
  {
    "code" : "02070621000177",
    "display" : "PREFEITURA MUNICIPAL DE ARAGUACEMA"
  },
  {
    "code" : "03238987000175",
    "display" : "MUNICIPIO DE MARCELANDIA"
  },
  {
    "code" : "25063918000100",
    "display" : "MUNICIPIO DE SANTA FE DO ARAGUAIA"
  },
  {
    "code" : "07620396000119",
    "display" : "PREF MUN BARRO"
  },
  {
    "code" : "34925230000183",
    "display" : "MUNICIPIO DE SERRA DO NAVIO"
  },
  {
    "code" : "03112386001940",
    "display" : "POSTO DE FRONTEIRA DO BONFIM RR ANVISA"
  },
  {
    "code" : "13655089000176",
    "display" : "MUNICIPIO DE CRISTOPOLIS"
  },
  {
    "code" : "08810350000125",
    "display" : "MUNICIPIO DE INGA"
  },
  {
    "code" : "10291177000148",
    "display" : "PREFEITURA MUNICIPAL DO RIO FORMOSO"
  },
  {
    "code" : "14210389000104",
    "display" : "MUNICIPIO DE IBIRAPUA"
  },
  {
    "code" : "94442282000120",
    "display" : "CENTRO DE ATENDIMENTO PARA ENFRENTAMENTO A COVID 19"
  },
  {
    "code" : "13626908000157",
    "display" : "MUNICIPIO DE SANTA BARBARA"
  },
  {
    "code" : "01612906000120",
    "display" : "PREFEITOURA MNUNICIPAL DE BOA VENTURA DE SAO ROQUE"
  },
  {
    "code" : "37464955000100",
    "display" : "PREFEITURA MUNICIPAL DE GLORIA DOESTE"
  },
  {
    "code" : "88821079000162",
    "display" : "MUNICIPIO DE RIO PARDO"
  },
  {
    "code" : "80637424000109",
    "display" : "MUNICIPIO FORMOSA DO SUL"
  },
  {
    "code" : "18302299000102",
    "display" : "PREFEITURA MUNICIPAL DE CAETE"
  },
  {
    "code" : "01612371000197",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PORTO DO MANGUE"
  },
  {
    "code" : "01612323000107",
    "display" : "PREFEITURA MUNICIPAL DE CENTRO NOVO DO MARANHAO"
  },
  {
    "code" : "08942610000116",
    "display" : "CENTRO MEDICO DA POLICIA MILITAR DO DISTRITO FEDERAL"
  },
  {
    "code" : "13234000000106",
    "display" : "MUNICIPIO DE BURITIRAMA"
  },
  {
    "code" : "01614519000122",
    "display" : "MUNICIPIO DE NOVA LACERDA"
  },
  {
    "code" : "76995323000124",
    "display" : "PREFEITURA MUNICIPAL DE MARIOPOLIS"
  },
  {
    "code" : "12200135000180",
    "display" : "MUNICIPIO DE MACEIO"
  },
  {
    "code" : "10130755000164",
    "display" : "MUNICIPIO DE ANGELIM"
  },
  {
    "code" : "95583571000102",
    "display" : "MUNICIPIO DE MARIPA"
  },
  {
    "code" : "45726445000191",
    "display" : "MUNICIPIO DE UNIAO PAULISTA"
  },
  {
    "code" : "45739174000109",
    "display" : "PREFEITURA MUNICIPAL DA ESTANCIA DE AGUAS DE SAO PEDRO"
  },
  {
    "code" : "08894859000101",
    "display" : "UNIDADE MOVEL"
  },
  {
    "code" : "08170540000125",
    "display" : "MUNICIPIO DE MAXARANGUAPE"
  },
  {
    "code" : "56901275000150",
    "display" : "PREFEITURA MUNICIPAL DE ARUJA"
  },
  {
    "code" : "08884066000101",
    "display" : "MUNICIPIO DE VARZEA"
  },
  {
    "code" : "18094862000196",
    "display" : "MUNICIPIO DE SANTA RITA DE IBITIPOCA"
  },
  {
    "code" : "07356999000155",
    "display" : "CONSORCIO INTERMUNICIPAL DE ESPECIALIDADES CIESP"
  },
  {
    "code" : "03173317000118",
    "display" : "MUNICIPIO DE NOVA ANDRADINA"
  },
  {
    "code" : "06158729000177",
    "display" : "MUNICIPIO DE MATINHA"
  },
  {
    "code" : "87612917000125",
    "display" : "MUNICIPIO DE FREDERICO WESTPHALEN"
  },
  {
    "code" : "27165562000141",
    "display" : "FUNDO MUNICIPAL DE SAUDE DO MUNICIPIO DE AFONSO CLAUDIO"
  },
  {
    "code" : "03354560000302",
    "display" : "MUNICIPIO DE RIO VERDE DE MATO GROSSO"
  },
  {
    "code" : "45370707000128",
    "display" : "PREFEITURA MUNICIPAL DE PITANGUEIRAS"
  },
  {
    "code" : "13697206000164",
    "display" : "PREFEITURA MUNICIPAL DE JANDAIRA"
  },
  {
    "code" : "06331110000112",
    "display" : "PREFEITURA MUNICIPAL DE COROATA"
  },
  {
    "code" : "84154186000123",
    "display" : "FUNDACAO DE ATENDIMENTO SOCIOEDUCATIVO DO PARA FASEPA"
  },
  {
    "code" : "11097250000108",
    "display" : "UNICIPIO DE LAGOA DO IATENGA"
  },
  {
    "code" : "08357642000154",
    "display" : "MUNICIOPIO DE JOSE DA PENHA"
  },
  {
    "code" : "13782479000107",
    "display" : "MUNICIPIO DE BOTUPORA"
  },
  {
    "code" : "02917132000108",
    "display" : "PREFEITURA MUNICIPAL DE JEQUIA DA PRAIA"
  },
  {
    "code" : "01858918000139",
    "display" : "MUNICIPIO DE SAO BRAZ DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "13825484000150",
    "display" : "PREFEITURA MUNICIPAL DE AMARGOSA"
  },
  {
    "code" : "66234345000118",
    "display" : "MUNICIPIO DE PALMOPOLIS"
  },
  {
    "code" : "18094763000104",
    "display" : "MUNICIPIO DE ANTONIO CARLOS"
  },
  {
    "code" : "07623366000166",
    "display" : "MUNICIPIO DE PIRAPEMAS"
  },
  {
    "code" : "82777335000185",
    "display" : "MUNICIPIO DE ANITA GARIBALDI"
  },
  {
    "code" : "13120613000104",
    "display" : "MUNICIPIO DE LARANJEIRAS"
  },
  {
    "code" : "87482535000124",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13113626000156",
    "display" : "ACADEMIA DE SAUDE"
  },
  {
    "code" : "75798355000177",
    "display" : "MUNICIPIO DE INDIANOPOLIS"
  },
  {
    "code" : "01610910000159",
    "display" : "PREFEITURA MUNICIPAL DE BARRA DO QUARAI"
  },
  {
    "code" : "75771246000166",
    "display" : "ACADEMIA DE SAUDE DE MARUMBI"
  },
  {
    "code" : "05846704000101",
    "display" : "PREFEITURA MUNICIPAL DE MOCAJUBA"
  },
  {
    "code" : "95951323000177",
    "display" : "PREFEITURA MUNICIPAL DE SANTA TEREZINHA"
  },
  {
    "code" : "02382836000123",
    "display" : "PREFEITURA MUNICIPAL DERUBIATABA"
  },
  {
    "code" : "13607635000101",
    "display" : "PREFEITURA MUNICIPAL DE CANDEAL"
  },
  {
    "code" : "05746341000124",
    "display" : "SERGIO CARLOS SOUZA"
  },
  {
    "code" : "08996886000187",
    "display" : "MUNICIPIO DE JUAZEIRINHO"
  },
  {
    "code" : "80620172000105",
    "display" : "UAPSF NOVA TEBAS"
  },
  {
    "code" : "14100747000126",
    "display" : "MUNICIPIO DE RIACHAO DAS NEVES"
  },
  {
    "code" : "12350146000146",
    "display" : "MUNICIPIO DE OLHO DAGUA DO CASADO"
  },
  {
    "code" : "01542811000187",
    "display" : "TERAPIA INTENSIVA NEONATAL E PEDIATRICA SUL FLUMINENSE LTDA"
  },
  {
    "code" : "07387525000170",
    "display" : "PREFEITURA MUNICIPAL DE ARATUBA"
  },
  {
    "code" : "01612438000193",
    "display" : "MUNICIPIO DE SANTA MARIA"
  },
  {
    "code" : "13269634000196",
    "display" : "MUNICIPIO DE SANTA LUZIA"
  },
  {
    "code" : "01303221000100",
    "display" : "MUNICIPIO DE GOIANDIRA"
  },
  {
    "code" : "25944455000196",
    "display" : "UNIVERSIDADE FEDERAL DE VICOSA"
  },
  {
    "code" : "75799577000104",
    "display" : "MUNICIPIO DE NOVA OLIIMPIA"
  },
  {
    "code" : "01612551000179",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO AZUL"
  },
  {
    "code" : "01756741000160",
    "display" : "MUNICIPIO DE BRAZABRANTES"
  },
  {
    "code" : "13071220000158",
    "display" : "MUNICIPIO DE PIRAI DO NORTE"
  },
  {
    "code" : "11118393000159",
    "display" : "UNIVERSIDADE FEDERAL DO OESTE DO PARA UFOPA"
  },
  {
    "code" : "44660272000193",
    "display" : "CENTRO DE ATENCAO PSICOSSOCIAL DE CORDEIROPOLIS"
  },
  {
    "code" : "46634127000163",
    "display" : "PREFEITURA MUNICIPAL DE ITATINGA"
  },
  {
    "code" : "13913355000113",
    "display" : "MUNICIPIO DE CALDEIRAO GRANDE"
  },
  {
    "code" : "08153454000104",
    "display" : "PREFEITURA MUNICIPAL DE RIACHO DA CRUZ"
  },
  {
    "code" : "08925968000130",
    "display" : "MUNICIPIO DE DESTERRO"
  },
  {
    "code" : "91699454000158",
    "display" : "ALFANALISES LABORATORIO DE ANALISES CLINICAS LTDA"
  },
  {
    "code" : "82951195000110",
    "display" : "CENTRO DE ATENDIMENTO COVID 19 ANGELINA"
  },
  {
    "code" : "75741355000130",
    "display" : "MUNICIPIO DE SAO JOAO DO IVAI"
  },
  {
    "code" : "07733793000105",
    "display" : "MUNICIPIO DE MUCAMBO"
  },
  {
    "code" : "83021857000115",
    "display" : "PRONTO ATENDIMENTO AMBULATORIAL PAM"
  },
  {
    "code" : "82845744000171",
    "display" : "MUNICIPIO DE MAJOR GERCINO"
  },
  {
    "code" : "08809071000141",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "15410665000140",
    "display" : "PREFEITURA DESELVIRIA"
  },
  {
    "code" : "87738530000110",
    "display" : "PREFEITURA MUNICIPAL DE SOLEDADE"
  },
  {
    "code" : "01612679000132",
    "display" : "PREFEITURA MUNICIPAL DE PAVUSSU"
  },
  {
    "code" : "01613770000172",
    "display" : "MUNICIPIO DE IMBAU"
  },
  {
    "code" : "14136816000151",
    "display" : "PREFEITURA MUNICIPAL DE CENTRAL"
  },
  {
    "code" : "07864604000125",
    "display" : "AGENCIA ESTADUAL DE VIGILANCIA EM SAUDE AGEVIS"
  },
  {
    "code" : "88600655000141",
    "display" : "AMBULATORIO DE SINDROMES RESPIRATORIAS"
  },
  {
    "code" : "10106243000162",
    "display" : "PREFEITURA MUNICIPAL DE TACARATU"
  },
  {
    "code" : "01612812000150",
    "display" : "FUNDO DE SAUDE DE SAO BERNARDINO SC"
  },
  {
    "code" : "84306737000127",
    "display" : "CENTRO DE ATENCAO PSICOSSOCIAL"
  },
  {
    "code" : "91900381000110",
    "display" : "MUNICIPIO DE MINAS DO LEAO"
  },
  {
    "code" : "45425899000122",
    "display" : "UNIMED DE BOTUCATU COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "08790172000118",
    "display" : "PREFEITURA MUNICIPAL DE SERRARIA"
  },
  {
    "code" : "13607346000102",
    "display" : "MUNICIPIO DE ANGUERA"
  },
  {
    "code" : "00237206000130",
    "display" : "PREFEITURA MUNICIPAL DE AUGUSTINOPOLIS"
  },
  {
    "code" : "14222012000175",
    "display" : "MUNICIPIO DE COCOS"
  },
  {
    "code" : "95583597000150",
    "display" : "PREFEITURA MUNICIPAL DE SAO PEDRO DO IGUACU"
  },
  {
    "code" : "84307974000102",
    "display" : "FUNDACAO UNIVERSIDADE DO VALE DO ITAJAI"
  },
  {
    "code" : "04735513000100",
    "display" : "IN FOCO CENTRO DE TRAT DA ENDOMETRIOSE E ENDO GINECOLOGICA"
  },
  {
    "code" : "87615449000142",
    "display" : "PREFEITURA MUNICIPAL DE TAPEJARA"
  },
  {
    "code" : "12333746000104",
    "display" : "PREFEITURA MUNICIPAL DE VICOSA"
  },
  {
    "code" : "12241865000129",
    "display" : "PREFEITURA MUNICIPAL DE TANQUE DARCA"
  },
  {
    "code" : "89971758000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO MIGUEL DAS MISSOES"
  },
  {
    "code" : "94577632000166",
    "display" : "PREFEITURA MUNICIPAL DE SINIMBU"
  },
  {
    "code" : "83021865000161",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01365961000162",
    "display" : "PREMIER SAUDE PRESTACAO DE SERVICOS LTDA"
  },
  {
    "code" : "20611810000191",
    "display" : "FUNDACAO PERCIVAL FARQUHAR"
  },
  {
    "code" : "02875123000100",
    "display" : "SMS DE AGRICOLANDIA"
  },
  {
    "code" : "11216262000104",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE VASSOURAS"
  },
  {
    "code" : "60975976000101",
    "display" : "ASSOCIACAO BENEFICENTE NOSSA SENHORA DE NAZARE"
  },
  {
    "code" : "87862397000109",
    "display" : "MUNICIPIO DE GUAPORE"
  },
  {
    "code" : "76235761000194",
    "display" : "PREFEITURA MUNICIPAL DE ANDIRA"
  },
  {
    "code" : "82662958000102",
    "display" : "FUNDACAO UNIVERSIDADE REGIONAL DE BLUMENAU"
  },
  {
    "code" : "25105255000140",
    "display" : "MUNICIPIO DE COLINAS DO SUL"
  },
  {
    "code" : "76179837000101",
    "display" : "PREFEITURA MUNICIPAL DE PORTO AMAZONAS"
  },
  {
    "code" : "70946009000175",
    "display" : "MUNICIPIO DE SAO ROQUE"
  },
  {
    "code" : "03072388000124",
    "display" : "POLICIA CIVIL DO ESTADO DO AMAZONAS"
  },
  {
    "code" : "25944455000781",
    "display" : "UNIVERSIDADE FEDERAL DE VICOSA"
  },
  {
    "code" : "24176307000106",
    "display" : "MUNICIPIO DE ESTRELA DE ALAGOAS"
  },
  {
    "code" : "18298174000148",
    "display" : "FARMACIA MUNICIPAL DE CORREGO DANTA"
  },
  {
    "code" : "01616255000146",
    "display" : "PREFEITURA MUNICIPAL DE GUAMIRANGA"
  },
  {
    "code" : "01612631000124",
    "display" : "PREFEITURA MUNICIPAL DE TUFILANDIA"
  },
  {
    "code" : "06741565000106",
    "display" : "PREFEITURA MUNICIPAL DE MILHA"
  },
  {
    "code" : "09150087000158",
    "display" : "ACADEMIA DA SAUDE I DE SANTANA DE MANGUEIRA PB"
  },
  {
    "code" : "13913389000108",
    "display" : "MUNICIPIO DE VARZEA DO POCO"
  },
  {
    "code" : "06054266000101",
    "display" : "MUNICIPIO DE CAJAPIO"
  },
  {
    "code" : "07705817000104",
    "display" : "MUNICIPIO DE TAMBORIL"
  },
  {
    "code" : "01609780000134",
    "display" : "MUNICIPIO DE VARJAO DE MINAS"
  },
  {
    "code" : "13698758000197",
    "display" : "MUNICIPIO DE UAUA"
  },
  {
    "code" : "67662437000161",
    "display" : "PREFEITURA MUNICIPAL DE EUCLIDES DA CUNHA PAULISTA"
  },
  {
    "code" : "95548400000142",
    "display" : "MUNICIPIO DE MAUA DA SERRA"
  },
  {
    "code" : "44493575000169",
    "display" : "PREFEITURA MUNICIPAL DE FLORINEA"
  },
  {
    "code" : "18602029000109",
    "display" : "MUNICIPIO DE CARMO DO PARANAIBA"
  },
  {
    "code" : "95594776000193",
    "display" : "PREFEITURA MUNICIPAL DE SANTA LUCIA"
  },
  {
    "code" : "45176153000122",
    "display" : "UNIVERSIDADE DE TAUBATE"
  },
  {
    "code" : "82926593000186",
    "display" : "MUNICIPIO DE SANTA ROSA DE LIMA"
  },
  {
    "code" : "82836818000103",
    "display" : "CENTRAL MUNICIPAL DE ARMAZENAMENTO E DISTRIBUICAO DE IMUNOBI"
  },
  {
    "code" : "88814199000132",
    "display" : "MUNICIPIO DE SANTO ANTONIO DA PATRULHA"
  },
  {
    "code" : "75771204000125",
    "display" : "MUNIICIPIO DE JANDAIA DO SUL"
  },
  {
    "code" : "98671597000109",
    "display" : "FARMACIA PUBLICA MUNICIPAL"
  },
  {
    "code" : "82960758000136",
    "display" : "PREFEITURA MUNICIPAL DE JACINTO MACHADO"
  },
  {
    "code" : "01612531000106",
    "display" : "MUNICIPIO DE APICUM ACU"
  },
  {
    "code" : "27167345000190",
    "display" : "PREFEITURA MUNICIPAL DE MANTENOPOLIS"
  },
  {
    "code" : "01612533000197",
    "display" : "MUNICIPIO DE TURILANDIA"
  },
  {
    "code" : "02644351000160",
    "display" : "ACADEMIA DE SAUDE II"
  },
  {
    "code" : "03107539000132",
    "display" : "PREFEITURA MUNICIPAL DE PORTO MURTINHO"
  },
  {
    "code" : "01203485000183",
    "display" : "AGENCIA DE COOPERACAO INTERMUNICIPAL EM SAUDE PE DA SERRA"
  },
  {
    "code" : "87612800000141",
    "display" : "MUNICIPIO DE TRES DE MAIO"
  },
  {
    "code" : "00394544009565",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "78279973000107",
    "display" : "PREFEITURA MUNICIPAL DE TURVO"
  },
  {
    "code" : "83102723000129",
    "display" : "MUNICIPIO DE SALETE"
  },
  {
    "code" : "01613989000171",
    "display" : "MUNICIPIO DE JAQUEIRA"
  },
  {
    "code" : "04219343000100",
    "display" : "MUNICIPIO DE SANTA MARGARIDA DO SUL"
  },
  {
    "code" : "66232547000120",
    "display" : "PREFEITURA MUNICIPAL DE DURANDE"
  },
  {
    "code" : "91573048000144",
    "display" : "MUNICIPIO DE ITACURUBI"
  },
  {
    "code" : "83102616000109",
    "display" : "MUNICIPIO DE ATALANTA"
  },
  {
    "code" : "11361854000110",
    "display" : "MUNICIPIO DE FREI MIGUELINHO"
  },
  {
    "code" : "17754169000130",
    "display" : "MUNICIPIO DE MONJOLOS"
  },
  {
    "code" : "46523007000199",
    "display" : "PREFEITURA MUNICIPAL DE PIRAPORA DO BOM JESUS"
  },
  {
    "code" : "77877116000138",
    "display" : "MUNICIPIO DE TUPASSI"
  },
  {
    "code" : "01492098000104",
    "display" : "PREFEITURA MUNICIPAL DE AMARALINA"
  },
  {
    "code" : "18296657000103",
    "display" : "PREFEITURA MUNICIPAL DE CEDRO DO ABAETE"
  },
  {
    "code" : "02075216000141",
    "display" : "PREFEITURA MUNICIPAL DE FORMOSO DO ARAGUAIA"
  },
  {
    "code" : "08114753000130",
    "display" : "PREFEITURA MUNICIPAL DE TAIPU"
  },
  {
    "code" : "01367853000129",
    "display" : "PREFEITURA MUNICIPAL DE COMODORO"
  },
  {
    "code" : "02186757000147",
    "display" : "PREFEITURA MUNICIPAL DE ITAJA"
  },
  {
    "code" : "13717798000139",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE DUTRA"
  },
  {
    "code" : "76238443000187",
    "display" : "PM DE GUAIRACA"
  },
  {
    "code" : "80542764000148",
    "display" : "PREFEITURA MUNICIPAL DE PORECATU"
  },
  {
    "code" : "77774859000182",
    "display" : "PREFEITURA MUNICIPAL DE REBOUCAS"
  },
  {
    "code" : "18080655000182",
    "display" : "MUNICIPIO DE ENGENHEIRO CALDAS"
  },
  {
    "code" : "18080887000130",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE FERNANDES TOURINHO"
  },
  {
    "code" : "27638436000167",
    "display" : "SOCIEDADE BENEFICENTE E CULTURAL DE MONTANHA"
  },
  {
    "code" : "27155761000179",
    "display" : "OBRAS SOCIAIS DA COMUNIDADE DE VINHATICO"
  },
  {
    "code" : "95585444000142",
    "display" : "PREFEITURA MUNICIPAL DE HONORIO SERPA"
  },
  {
    "code" : "76208818000166",
    "display" : "PREFEITURA MUNICIPAL DE GUARANIACU"
  },
  {
    "code" : "76017474000108",
    "display" : "PREFEITURA MUNICIPAL DE GUARATUBA"
  },
  {
    "code" : "01988914000175",
    "display" : "PREFEITURA MUNICIPAL DE CORONEL SAPUCAIA"
  },
  {
    "code" : "11410879000166",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE TIMON"
  },
  {
    "code" : "18457283000160",
    "display" : "PREFEITURA MUNICIPAL DE SAO FRANCISCO DE SALES"
  },
  {
    "code" : "01051819000140",
    "display" : "MUNICIPIO DE UNIAO DE MINAS"
  },
  {
    "code" : "18675892000196",
    "display" : "MUNICIPIO DE BOM REPOUSO"
  },
  {
    "code" : "18094813000153",
    "display" : "PREFEITURA MUNICIPAL DE DESTERRO DO MELO"
  },
  {
    "code" : "19718386000108",
    "display" : "PREFEITURA MUNICIPAL DE ITAVERAVA"
  },
  {
    "code" : "20356739000148",
    "display" : "PREFEITURA MUNICIPAL DE JECEABA"
  },
  {
    "code" : "24179426000112",
    "display" : "PREFEITURA MUNICIPAL DE LAMIM"
  },
  {
    "code" : "18316174000123",
    "display" : "PREFEITURA MUNICIPAL DE AMPARO DO SERRA"
  },
  {
    "code" : "24179665000172",
    "display" : "PREFEITURA MUNICIPAL DE RIO ESPERA"
  },
  {
    "code" : "18094854000140",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE SANTA BARBARA DO TUGURIO"
  },
  {
    "code" : "08701062000132",
    "display" : "MUNICIPIO DE AREIAL"
  },
  {
    "code" : "01612685000190",
    "display" : "PREFEITURA MUNICIPAL AREIA DE BARAUNAS"
  },
  {
    "code" : "13066068000115",
    "display" : "PREFEITURA MUNICIPAL DE BONINAL"
  },
  {
    "code" : "01613076000155",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CURRAL DE DENTRO"
  },
  {
    "code" : "22082182000120",
    "display" : "SMS DE JOAQUIM PIRES"
  },
  {
    "code" : "04533113000103",
    "display" : "PREFEITURA MUNICIPAL DE NOVO AIRAO"
  },
  {
    "code" : "92450733000146",
    "display" : "PREFEITURA MUNICIPAL DE CHARRUA"
  },
  {
    "code" : "01610869000110",
    "display" : "PREFEITURA MUNICIPAL DE CHUVISCA"
  },
  {
    "code" : "76970300000165",
    "display" : "PREFEITURA MUNICIPAL DE NOSSA SENHORA DAS GRACAS"
  },
  {
    "code" : "83102756000179",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE RIO NEGRINHO"
  },
  {
    "code" : "10377912000130",
    "display" : "PREFEITURA MUNICIPAL DE RIO NEGRINHO"
  },
  {
    "code" : "87897740000150",
    "display" : "MUNICIPIO DE SANTIAGO"
  },
  {
    "code" : "87613436000134",
    "display" : "PREFEITURA MUNICIPAL DE ERVAL GRANDE"
  },
  {
    "code" : "45318466000178",
    "display" : "VIGILANCIA SANITARIA MUNICIPAL DE PEDREGULHO"
  },
  {
    "code" : "75789552000120",
    "display" : "PREFEITURA MUNICIPAL DE JUSSARA"
  },
  {
    "code" : "08866501000167",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "10267363000141",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ENCANTO"
  },
  {
    "code" : "32699142000185",
    "display" : "ULTRAPREV CLINICA DE ULTRASSONOGRAFIA E PREVENCAO S C LTDA"
  },
  {
    "code" : "25040122000132",
    "display" : "PREFEITURA MUNICIPAL DE GOUVELANDIA"
  },
  {
    "code" : "01612819000172",
    "display" : "MUNICIPIO DE BANDEIRANTES DO TOCANTINS"
  },
  {
    "code" : "06000244000150",
    "display" : "MUNICIPIO DE ALCANTARA"
  },
  {
    "code" : "12248100000110",
    "display" : "MUNICIPIO DE JUNDIA"
  },
  {
    "code" : "88123492000153",
    "display" : "PREFEITURA MUNICIPAL DE QUARAI"
  },
  {
    "code" : "18477315000190",
    "display" : "PREFEITURA MUNICIPAL DE CARLOS CHAGAS"
  },
  {
    "code" : "08078958000107",
    "display" : "PREFEITURA MUNICIPAL DE RUY BARBOSA"
  },
  {
    "code" : "13752993000108",
    "display" : "MUNICIPIO DE ITORORO"
  },
  {
    "code" : "01612482000101",
    "display" : "MUNICIPIO DE GAMELEIRAS"
  },
  {
    "code" : "76995414000160",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "09025670000137",
    "display" : "LIRA IMAGEM LTDA"
  },
  {
    "code" : "01613086000190",
    "display" : "PREFEITURA MUNICIPAL DE CHAPADA DA NATIVIDADE"
  },
  {
    "code" : "01612489000115",
    "display" : "POLO DE ACADEMIA DE SAUDE DE CHAPADA GAUCHA"
  },
  {
    "code" : "01612537000175",
    "display" : "PREFEITURA MUNICIPAL DE PERITORO"
  },
  {
    "code" : "01613094000137",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "05505839000103",
    "display" : "PREFEITURA MUNICIPAL DE URBANO SANTOS"
  },
  {
    "code" : "28700530000161",
    "display" : "INSTITUTO MARIA SCHMITT DE DESENVOLVIMENTO DE ENSINO IMAS"
  },
  {
    "code" : "33000670000167",
    "display" : "PREFEITURA MUNICIPAL DE PONTAL DO ARAGUAIA"
  },
  {
    "code" : "00236968000111",
    "display" : "MUNICIPIO DE NOVA CRIXAS"
  },
  {
    "code" : "13110408000168",
    "display" : "PREFEITURA MUNICIPAL DE SIRIRI"
  },
  {
    "code" : "44482552000159",
    "display" : "PREFEITURA MUNICIPAL DE ORIENTE"
  },
  {
    "code" : "76290709000130",
    "display" : "MUNICIPIO DE ASSAI"
  },
  {
    "code" : "46599833000111",
    "display" : "PREFEITURA MUNICIPAL DE VALENTIM GENTIL"
  },
  {
    "code" : "18303180000146",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "87613444000180",
    "display" : "ACADEMIA DE SAUDE AR LIVRE CAMP SUL"
  },
  {
    "code" : "08357667000158",
    "display" : "ACADEMIA DA SAUDE TENENTE ANANIAS"
  },
  {
    "code" : "22541874000199",
    "display" : "PREFEITURA MUNICIPAL DE MONSENHOR PAULO"
  },
  {
    "code" : "83021881000154",
    "display" : "PREFEITURA MUNICIPAL DE SAUDADES"
  },
  {
    "code" : "04213870000108",
    "display" : "SECRETARIA MUNICIPAL DA SAUDE DE PINHAL DA SERRA"
  },
  {
    "code" : "94704020000197",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO PLANALTO"
  },
  {
    "code" : "08160467000100",
    "display" : "SMS DE SAO BENTO DO TRAIRI"
  },
  {
    "code" : "75380071000166",
    "display" : "PREFEITURA MUNICIPAL DE RONDON"
  },
  {
    "code" : "08351819000105",
    "display" : "PREFEITURA MUNICIPAL DE CAICARA DO RIO DO VENTO"
  },
  {
    "code" : "06157051000108",
    "display" : "PREFEITURA MUNICIPAL DE GODOFREDO VIANA"
  },
  {
    "code" : "08181562000190",
    "display" : "PREFEITURA MUNICIPAL DE FLORANIA"
  },
  {
    "code" : "95640553000115",
    "display" : "MUNICIPIO DE IVATE"
  },
  {
    "code" : "04215971000100",
    "display" : "PREFEITURA MUNICIPAL DE CAPAO BONITO DO SUL"
  },
  {
    "code" : "04477568000159",
    "display" : "UNIDADE BASICA DE SAUDE FLUVIAL IGARACU"
  },
  {
    "code" : "76002674000197",
    "display" : "PREFEITURA MUNICIPAL DE QUITANDINHA"
  },
  {
    "code" : "01053715000175",
    "display" : "ODONTO DIGITAL LTDA"
  },
  {
    "code" : "06140818000196",
    "display" : "PREFEITURA MUNICIPAL DE MIRADOR"
  },
  {
    "code" : "04247441000143",
    "display" : "PREFEITURA MUNICIPAL DE CANUTAMA"
  },
  {
    "code" : "08945727000153",
    "display" : "MUNICIPIO DE PAULISTA"
  },
  {
    "code" : "43206424000110",
    "display" : "PREFEITURA MUNICIPAL DE ALVARES MACHADO"
  },
  {
    "code" : "09151598000194",
    "display" : "MUNICIPIO DE VISTA SERRANA"
  },
  {
    "code" : "78121985000109",
    "display" : "MUNICIPIO DE BOA VISTA DA APARECIDA"
  },
  {
    "code" : "77817476000144",
    "display" : "MUNICIPIO DE DIAMANTE D OESTE"
  },
  {
    "code" : "05648738000183",
    "display" : "PREFEITURA MUNICIPAL DE VARGEM GRANDE"
  },
  {
    "code" : "01615008000125",
    "display" : "MUNICIPIO DE FREI LAGONEGRO"
  },
  {
    "code" : "09413200000140",
    "display" : "IMUNOGENE LABORATORIOS DE PATOLOGIA CLINICA LTDA"
  },
  {
    "code" : "46585956000101",
    "display" : "PREFEITURA MUNICIPAL DE CANANEIA"
  },
  {
    "code" : "46634200000105",
    "display" : "PREFEITURA MUNICIPAL DE ITAI"
  },
  {
    "code" : "01613121000171",
    "display" : "PREFEITURA MUNICIPAL DE SAO FELIX DE MINAS"
  },
  {
    "code" : "41522327000100",
    "display" : "PM DE LAGOA ALEGRE"
  },
  {
    "code" : "12247631000199",
    "display" : "MUNICIPIO DE SAO SEBASTIAO"
  },
  {
    "code" : "13700174000109",
    "display" : "MUNICIPIO DE DARIO MEIRA"
  },
  {
    "code" : "10091619000102",
    "display" : "MUNICIPIO DE CACHOEIRINHA"
  },
  {
    "code" : "13097068000182",
    "display" : "POSTO DE SAUDE DA BOA VISTA"
  },
  {
    "code" : "13099882000136",
    "display" : "PREFEITURA MUNICIPAL DE CARIRA"
  },
  {
    "code" : "46634473000141",
    "display" : "CENTRAL DE REGULACAO SECRETARIA MUNICIPAL SAUDE PILAR DO SUL"
  },
  {
    "code" : "67360446000106",
    "display" : "PREFEITURA MUNICIPAL DE RIBEIRAO GRANDE"
  },
  {
    "code" : "09084088000141",
    "display" : "LABORATORIO MUNICIPAL DE ANALISES CLINICAS"
  },
  {
    "code" : "18338152000164",
    "display" : "PREFEITURA MUNICIPAL DE CORONEL PACHECO"
  },
  {
    "code" : "04217437000132",
    "display" : "SAMU 192 BASE DESCENTRALIZADA ACEGUA RS"
  },
  {
    "code" : "46611117000102",
    "display" : "PREFEITURA MUNICIPAL DE URANIA"
  },
  {
    "code" : "04326257000199",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13982590000147",
    "display" : "MUNICIPIO DE PALMAS DE MONTE ALTO"
  },
  {
    "code" : "03747649000169",
    "display" : "PREFEITURA MUNICIPAL DE ANGELICA"
  },
  {
    "code" : "08077273000146",
    "display" : "PREFEITURA MUNICIPAL DE GROSSOS"
  },
  {
    "code" : "11364289000144",
    "display" : "POSTO DE SAUDE SANTO ANTONIO"
  },
  {
    "code" : "44446904000110",
    "display" : "UBS HORTIFRUTIGRANJEIRO DE PEREIRA BARRETO"
  },
  {
    "code" : "01614878000180",
    "display" : "PREFEITURA MUNICIPAL DE JATOBA"
  },
  {
    "code" : "49559255000188",
    "display" : "INSTITUTO SAO LUCAS SR LTDA EPP"
  },
  {
    "code" : "13635016000201",
    "display" : "PREFEITURA DE PORTO SEGURO"
  },
  {
    "code" : "11196842000187",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ITARUMA"
  },
  {
    "code" : "13752415000163",
    "display" : "MUNICIPIO DE FIRMINO ALVES"
  },
  {
    "code" : "18675900000102",
    "display" : "PREFEITURA MUNICIPAL DE ESPIRITO SANTO DO DOURADO"
  },
  {
    "code" : "19243500000182",
    "display" : "PREFEITURA MUNICIPAL DE SAO PEDRO DOS FERROS"
  },
  {
    "code" : "27174077000134",
    "display" : "MUNICIPIO DE CONCEICAO DA BARRA"
  },
  {
    "code" : "13988324000121",
    "display" : "MUNICIPIO DE ITIUBA"
  },
  {
    "code" : "08917080000156",
    "display" : "CAPS INFANTIL CASA DE LORENZO"
  },
  {
    "code" : "88067780000138",
    "display" : "EQUIPE DE SAUDE DA FAMILIA AMORAS"
  },
  {
    "code" : "75741330000137",
    "display" : "MUNICIPIO DE IVAIPORA"
  },
  {
    "code" : "14196703000141",
    "display" : "MUNICIPIO DE SERROLANDIA"
  },
  {
    "code" : "18715458000192",
    "display" : "PREFEITURA MUNICIPAL"
  },
  {
    "code" : "92871466000180",
    "display" : "MUNICIPIO DE PICADA CAFE"
  },
  {
    "code" : "08113896000127",
    "display" : "MUNICIPIO DE PEDRA GRANDE"
  },
  {
    "code" : "37420676000144",
    "display" : "PREFEITURA MUNICIPAL DE CENTENARIO"
  },
  {
    "code" : "78511052000110",
    "display" : "MUNICIPIO DE ABDON BATISTA"
  },
  {
    "code" : "17747957000107",
    "display" : "MUNICIPIO DE OLIVEIRA FORTES"
  },
  {
    "code" : "17935396000161",
    "display" : "PREFEITURA MUNICIPAL DE CAMANDUCAIA"
  },
  {
    "code" : "18094789000152",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "95591764000105",
    "display" : "UNIVERSIDADE FEDERAL DE SANTA MARIA"
  },
  {
    "code" : "00494870000164",
    "display" : "UNIMED DE IBITINGA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "18338293000187",
    "display" : "MUNICIPIO DE SIMAO PEREIRA"
  },
  {
    "code" : "00704788000117",
    "display" : "MUNICIPIO DE PIMENTEIRAS SECRETARIA DE SAUDE"
  },
  {
    "code" : "76973692000116",
    "display" : "PM QUERENCIA DO NORTE"
  },
  {
    "code" : "18332627000105",
    "display" : "PREFEITURA MUNICIPAL DE ALPERCATA"
  },
  {
    "code" : "18140806000140",
    "display" : "MUNICIPIO DE TAPIRA"
  },
  {
    "code" : "08422139000135",
    "display" : "CLINICA DE GINECOLOGIA E MASTOLOGIA COSTA OLIVEIRA S S"
  },
  {
    "code" : "13100102000120",
    "display" : "PREFEITURA MUNICIPAL DE FREI PAULO"
  },
  {
    "code" : "13810544000160",
    "display" : "MUNICIPIO DE LAJEDINHO"
  },
  {
    "code" : "07738057000131",
    "display" : "PREFEITURA MUNICIPAL DE PIQUET CARNEIRO"
  },
  {
    "code" : "82939414000145",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CATANDUVAS"
  },
  {
    "code" : "14196042000154",
    "display" : "MUNICIPIO DE TEOLANDIA"
  },
  {
    "code" : "18593111000114",
    "display" : "MUNICIPIO DE ABADIA DOS DOURADOS"
  },
  {
    "code" : "46410775000136",
    "display" : "PREFEITURA MUNICIPAL DE PEDREIRA"
  },
  {
    "code" : "13646922000112",
    "display" : "MUNICIPIO DE CRISOPOLIS"
  },
  {
    "code" : "12241675000101",
    "display" : "CENTRAL MUNICIPAL DE REDE DE FRIO QUEBRANGULO"
  },
  {
    "code" : "00007468000108",
    "display" : "MUNICIPIO DE MARA ROSA"
  },
  {
    "code" : "75438655000145",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "03056303000114",
    "display" : "CENTRAL MUNICIPAL DE REDE DE FRIO"
  },
  {
    "code" : "83102566000151",
    "display" : "MUNICIPIO DE MATOS COSTA"
  },
  {
    "code" : "08702862000178",
    "display" : "MUNICIPIO DE CABACEIRAS"
  },
  {
    "code" : "01614334000118",
    "display" : "MUNICIPIO DE PONTO BELO"
  },
  {
    "code" : "45353307000104",
    "display" : "CENTRO DE ATENDIMENTO ALA COVID 19"
  },
  {
    "code" : "08148488000100",
    "display" : "MUNICIPIO DE PILOES"
  },
  {
    "code" : "80636475000299",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CHAPECO"
  },
  {
    "code" : "18313825000121",
    "display" : "PREFEITURA MUNICIPAL DE IGARATINGA"
  },
  {
    "code" : "17695057000155",
    "display" : "PREFEITURA MUNICIPAL PRESIDENTE JUSCELINO"
  },
  {
    "code" : "18314625000193",
    "display" : "MUNICIPIO DE PRUDENTE DE MORAIS"
  },
  {
    "code" : "01178573000172",
    "display" : "PREFEITURA MUNICIPAL DE PALMINOPOLIS"
  },
  {
    "code" : "00079830000156",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01612538000110",
    "display" : "MUNICIPIO DE BOA VISTA"
  },
  {
    "code" : "23354848000114",
    "display" : "FUNDACAO EDUCACIONAL DE PATOS DE MINAS"
  },
  {
    "code" : "14237333000143",
    "display" : "PREFEITURA MUNICIPAL DE BELO CAMPO"
  },
  {
    "code" : "18317693000106",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS DO AMPARO"
  },
  {
    "code" : "23456650000141",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO LEOPOLDO"
  },
  {
    "code" : "24859332000194",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "76970391000139",
    "display" : "PM DE PARANAPOEMA"
  },
  {
    "code" : "75476556000158",
    "display" : "MUNICIPIO DE PARAISO DO NORTE"
  },
  {
    "code" : "76970334000150",
    "display" : "PREFEITURA MUNICIPAL DE PARANACITY"
  },
  {
    "code" : "17947615000122",
    "display" : "PREFEITURA MUNICIPAL DE LARANJAL"
  },
  {
    "code" : "18303172000108",
    "display" : "PREFEITURA MUNICIPAL DE CARMESIA"
  },
  {
    "code" : "18334292000164",
    "display" : "PREFEITURA MUNICIPAL DE IPANEMA"
  },
  {
    "code" : "78103884000105",
    "display" : "PREFEITURA MUNICIPAL DE NOVA PRATA DO IGUACU"
  },
  {
    "code" : "07726540000104",
    "display" : "PREFEITURA MUNICIPAL DE PEDRA BRANCA"
  },
  {
    "code" : "08113466000105",
    "display" : "PREFEITURA MUNICIPAL DE LAJES"
  },
  {
    "code" : "13464636000136",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BOA VISTA"
  },
  {
    "code" : "76413061000142",
    "display" : "PM DE NOVA ALIANCA DO IVAI"
  },
  {
    "code" : "08737785000191",
    "display" : "PREFEITURA MUNICIPAL DE FREI MARTINHO"
  },
  {
    "code" : "01616458000132",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DA BARRA"
  },
  {
    "code" : "18306670000104",
    "display" : "PREFEITURA MUNICIPAL DE SAO ROQUE DE MINAS"
  },
  {
    "code" : "01302603000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "18404939000187",
    "display" : "PREFEITURA MUNICIPAL DE NOVA MODICA"
  },
  {
    "code" : "18008896000110",
    "display" : "MUNICIPIO DE AIURUOCA"
  },
  {
    "code" : "18186346000191",
    "display" : "PREFEITURA MUNICIPAL DE ALAGOA"
  },
  {
    "code" : "88186754000129",
    "display" : "PREFEITURA MUNICIPAL DE PUTINGA"
  },
  {
    "code" : "08148439000178",
    "display" : "PREFEITURA MUNICIPAL DE FRANCISCO DANTAS"
  },
  {
    "code" : "08349052000180",
    "display" : "PREFEITURA MUNICIPAL DE FRUTUOSO GOMES"
  },
  {
    "code" : "17178195000167",
    "display" : "SOCIEDADE MINEIRA DE CULTURA"
  },
  {
    "code" : "42774281000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DA LAPA"
  },
  {
    "code" : "10560403000491",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "06151419000120",
    "display" : "PREFEITURA MUNICIPAL DE BACURI"
  },
  {
    "code" : "01612346000103",
    "display" : "PREFEITURA MUNICIPAL DE IGARAPE DO MEIO"
  },
  {
    "code" : "18299511000111",
    "display" : "PREFEITURA MUNICIPAL DE PASSABEM"
  },
  {
    "code" : "82892290000190",
    "display" : "PREFEITURA MUNICIPAL DE ANTONIO CARLOS"
  },
  {
    "code" : "92122712000100",
    "display" : "PREFEITURA MUNICIPAL DE TUPANDI"
  },
  {
    "code" : "94577616000173",
    "display" : "ACADEMIA DE SAUDE ANA CAROLINA"
  },
  {
    "code" : "94068236000103",
    "display" : "MUNICIPIO DE SERTAO SANTANA"
  },
  {
    "code" : "95422846000126",
    "display" : "MUNICIPIO DE ITAPERUCU"
  },
  {
    "code" : "45132719000114",
    "display" : "MUNICIPIO MARINOPOLIS"
  },
  {
    "code" : "18299529000113",
    "display" : "PREFEITUTA MUNICIPAL DE FERROS"
  },
  {
    "code" : "13284641000167",
    "display" : "FUNDO MUNICIPAL DE SAUDE DO MUNICIPIO MAETINGA"
  },
  {
    "code" : "08881567000126",
    "display" : "PREFEITURA MUNICIPAL DE QUIXABA"
  },
  {
    "code" : "01616678000166",
    "display" : "PREFEITURA MUNICIPAL DE JATOBA"
  },
  {
    "code" : "07683956000184",
    "display" : "PREF M ITAPAJE"
  },
  {
    "code" : "23060866000193",
    "display" : "PREFEITURA MUNICIPAL DE TERRA SANTA"
  },
  {
    "code" : "33254558000152",
    "display" : "PREFEITURA MUNICIPAL DE PORTO ALEGRE DO TOCANTINS"
  },
  {
    "code" : "06172720000110",
    "display" : "PRFEITURA MUNICIPAL DE SANTO ANTONIO DOS LOPES"
  },
  {
    "code" : "82558909000124",
    "display" : "MUNICIPIO DE LAURO MULLER"
  },
  {
    "code" : "49345911000140",
    "display" : "MUNICIPIO DE IEPE"
  },
  {
    "code" : "13627062000170",
    "display" : "MUNICIPIO DE SANTANOPOLIS"
  },
  {
    "code" : "05012896000576",
    "display" : "UNIVERSIDADE ESTADUAL DO PARANA"
  },
  {
    "code" : "25064023000190",
    "display" : "PREFEITURA MUNICIPAL DE CARRASCO BONITO"
  },
  {
    "code" : "07272636000131",
    "display" : "UNIVERSIDADE FEDERAL DO CEARA"
  },
  {
    "code" : "18712174000142",
    "display" : "POSTO DE COLETA MUNICIPAL"
  },
  {
    "code" : "08888950000106",
    "display" : "PREFEITURA MUNICIPAL DE JURU PB"
  },
  {
    "code" : "01602258000120",
    "display" : "MUNICIPIO DE NOVA CANDELARIA"
  },
  {
    "code" : "88811948000178",
    "display" : "PREFEITURA MUNICIPAL DE TAPES"
  },
  {
    "code" : "37465317000103",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DOI XINGU"
  },
  {
    "code" : "01809474000141",
    "display" : "PREFEITURA MUNCIIPAL DE NATIVIDADE"
  },
  {
    "code" : "13693650000101",
    "display" : "MUNICIPIO DE SANTA TERESINHA"
  },
  {
    "code" : "87613501000121",
    "display" : "PREFEITURA MUNICIPAL DE SELBACH"
  },
  {
    "code" : "76970326000103",
    "display" : "MUNICIPIO DE COLORADO"
  },
  {
    "code" : "59764944000188",
    "display" : "MUNICIPIO DE SUZANAPOLIS"
  },
  {
    "code" : "92406248000175",
    "display" : "MUNICIPIO DE ESTACAO"
  },
  {
    "code" : "45318789000161",
    "display" : "CLINICA ODONTOLOGICA HELIO MIGUEL"
  },
  {
    "code" : "76206457000119",
    "display" : "MUNICIPIO DE SANTA HELENA"
  },
  {
    "code" : "08355463000188",
    "display" : "MUNICIPIO DE SAO MIGUEL"
  },
  {
    "code" : "02024933000144",
    "display" : "MUNICIPIO DE ITAPIRAPUA"
  },
  {
    "code" : "01742695000140",
    "display" : "MUNICIPIO DE NOVA SANTA RITA SECRETARIA DE SAUDE"
  },
  {
    "code" : "17914128000163",
    "display" : "MUNICIPIO DE JACUTINGA"
  },
  {
    "code" : "01608905000101",
    "display" : "MUNICIPIO DE ERMO"
  },
  {
    "code" : "14147938000143",
    "display" : "VIGILANCIA SANITARIA"
  },
  {
    "code" : "44556033000198",
    "display" : "PREFEITURA MUNICIPAL DE REGINOPOLIS"
  },
  {
    "code" : "12248522000196",
    "display" : "PREFEITURA MUNICIPAL DE MARAGOGI"
  },
  {
    "code" : "18051524000177",
    "display" : "PREFEITURA MUNICIPAL DE FRANCISCO BADARO"
  },
  {
    "code" : "03217924000132",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "75772525000144",
    "display" : "PREFEITURA MUNICIPAL DE IGUARACU"
  },
  {
    "code" : "75425314000135",
    "display" : "MUNICIPIO DE SANTA TEREZINHA DE ITAIPU"
  },
  {
    "code" : "13891536000196",
    "display" : "PREFEITURA MUNICIPAL DE AMERICA DOURADA"
  },
  {
    "code" : "46634341000110",
    "display" : "PREFEITURA MUNICIPAL DE SARAPUI"
  },
  {
    "code" : "12242020000158",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE FELIZ DESERTO"
  },
  {
    "code" : "18392506000159",
    "display" : "PREFEITURA MUNICIPAL DE ALTO JEQUITIBA"
  },
  {
    "code" : "01551148000187",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS"
  },
  {
    "code" : "17744798000189",
    "display" : "PREFEITURA MUNICIPAL DE TABULEIRO"
  },
  {
    "code" : "18338855000192",
    "display" : "PREFEITURA MUNICIPAL DE TARUMIRIM"
  },
  {
    "code" : "05105200000122",
    "display" : "PREFEITURA MUNICIPAL DE MUANA"
  },
  {
    "code" : "10685971000176",
    "display" : "PREFEITURA MUNICIPAL DE SERRA TALHADA"
  },
  {
    "code" : "08999716000156",
    "display" : "MUNICIPIO DO LASTRO"
  },
  {
    "code" : "87860763000190",
    "display" : "PREFEITURA MUNICIPAL DE SALVADOR DO SUL"
  },
  {
    "code" : "01602022000194",
    "display" : "PREFEITURA MUNICIPAL DE BOA VISTA DO SUL"
  },
  {
    "code" : "18449132000160",
    "display" : "PREFEITURA MUNICIPAL DE FRUTAL"
  },
  {
    "code" : "12671814000137",
    "display" : "UNIVERSIDADE ESTADUAL DA PARAIBA"
  },
  {
    "code" : "75771238000110",
    "display" : "PREFEITURA MUNICIPAL DE KALORE"
  },
  {
    "code" : "03501525000107",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "03352986000157",
    "display" : "MUNICIPIO DE PEDRO GOMES"
  },
  {
    "code" : "24415077000190",
    "display" : "AMMI ASSISTENCIA MEDICA MATERNO INFANTIL LTDA"
  },
  {
    "code" : "08234148000100",
    "display" : "PREFEITURA MUNICIPAL DE MACAIBA"
  },
  {
    "code" : "76169879000161",
    "display" : "CENTRO DE SAUDE DE RESERVA"
  },
  {
    "code" : "11303093000140",
    "display" : "PREFEITURA MUNICIPAL DE MACAIBA"
  },
  {
    "code" : "95438412000114",
    "display" : "ASSOCIACAO PROENSINO EM SANTA CRUZ DO SUL"
  },
  {
    "code" : "80909617000163",
    "display" : "PREFEITURA MUNICIPAL DE SAO MANOEL DO PARANA"
  },
  {
    "code" : "13232913000185",
    "display" : "MUNICIPIO DE PE DE SERRA"
  },
  {
    "code" : "75731034000155",
    "display" : "PM DE CRUZEIRO DO SUL"
  },
  {
    "code" : "78640489000153",
    "display" : "UNIVERSIDADE ESTADUAL DE LONDRINA"
  },
  {
    "code" : "01619232000195",
    "display" : "PREFEITURA MUNICIPAL DE VILA VALERIO"
  },
  {
    "code" : "00394544017150",
    "display" : "MS INCA LAB DE IMUNOGENETICA INSTITUTO NACIONAL DE CANCER"
  },
  {
    "code" : "18026021000141",
    "display" : "PREFEITURA MUNICIPAL DE MARMELOPOLIS"
  },
  {
    "code" : "01612443000104",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS DO SUL"
  },
  {
    "code" : "46634093000107",
    "display" : "MUNICIPIO DE SALTO DE PIRAPORA"
  },
  {
    "code" : "78318359000107",
    "display" : "SERVICO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "76995380000103",
    "display" : "PREFEITURA MUNICIPAL DE SAO JORGE DOESTE"
  },
  {
    "code" : "76282649000104",
    "display" : "PREFEITURA MUNICIPAL DE SAO JORGE DO IVAI"
  },
  {
    "code" : "95589289000132",
    "display" : "PM NOVA ESPERANCA DO SUDOESTE"
  },
  {
    "code" : "75828418000190",
    "display" : "PREFEITURA MUNICIPAL DE NOVA FATIMA"
  },
  {
    "code" : "29524147000162",
    "display" : "CT SCAN CENTRO DE DIAGNOSTICO LTDA"
  },
  {
    "code" : "95684478000194",
    "display" : "PREFEITURA MUNICIPAL DE CANDOI"
  },
  {
    "code" : "95725438000143",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE GUAIRA"
  },
  {
    "code" : "76968064000142",
    "display" : "MUNICIPIO DE RIBEIRAO DO PINHAL"
  },
  {
    "code" : "16444150000124",
    "display" : "MUNICIPIO DE OUROLANDIA"
  },
  {
    "code" : "13675681000130",
    "display" : "MUNICIPAL DE PIATA"
  },
  {
    "code" : "25064007000106",
    "display" : "PREFEITURA MUNICIPAL DE SAO MIGUEL"
  },
  {
    "code" : "37344371000109",
    "display" : "PREFEITURA MUNICIPAL DE SAO SALVADOR"
  },
  {
    "code" : "01067933000169",
    "display" : "PREFEITURA MUNICIPAL DE NOVO ACORDO"
  },
  {
    "code" : "33265943000103",
    "display" : "PREFEITURA MUNICIPAL DE NOVO JARDIM"
  },
  {
    "code" : "27174085000180",
    "display" : "PREFEITURA MUNICIPAL DE PINHEIROS"
  },
  {
    "code" : "14626758000144",
    "display" : "SECRETARIA ESTADUAL DE SAUDE DA BAHIA SESAB"
  },
  {
    "code" : "01612476000146",
    "display" : "MUNICIPIO DE JAPONVAR"
  },
  {
    "code" : "18279083000165",
    "display" : "MUNICIPIO DE JEQUITAI"
  },
  {
    "code" : "07417536000156",
    "display" : "SMS DE CURRAL NOVO DO PIAUI"
  },
  {
    "code" : "03049185000117",
    "display" : "PMS DIRCEU ARCOVERDE"
  },
  {
    "code" : "02066120000117",
    "display" : "SMS DOM EXPEDITO LOPES"
  },
  {
    "code" : "01566621000108",
    "display" : "PREFEITURA MUNICIPAL DE FLOR DO SERTAO"
  },
  {
    "code" : "04880258000180",
    "display" : "PREFEITURA MUNICIPAL DE MARACANA"
  },
  {
    "code" : "00759222000192",
    "display" : "PREFEITURA MUNICIPAL DE DELMIRO GOUVEIA"
  },
  {
    "code" : "12250163000101",
    "display" : "PREFEITURA MUNICIPAL DE BELO MONTE"
  },
  {
    "code" : "13908728000168",
    "display" : "PREFEITURA MUNICIPAL DE ANTONIO GONCALVES"
  },
  {
    "code" : "08781791000146",
    "display" : "PREFEITURA MUNICIPAL DE CUITEGI"
  },
  {
    "code" : "03953718000190",
    "display" : "PREFEITURA MUNICIPAL DE DENISE"
  },
  {
    "code" : "15389596000130",
    "display" : "PREFEITURA MUNICIPAL DE COSTA RICA"
  },
  {
    "code" : "82963216000117",
    "display" : "PREFEITURA MUNICIPAL DE SOMBRIO"
  },
  {
    "code" : "75475442000193",
    "display" : "PM DE MIRADOR"
  },
  {
    "code" : "08357600000113",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE LUIS GOMES"
  },
  {
    "code" : "01612383000111",
    "display" : "PREFEITURA MUNICIPAL DE MAJOR SALES"
  },
  {
    "code" : "08085409000160",
    "display" : "PREFEITURA MUNICIPAL DE ANGICOS"
  },
  {
    "code" : "76105519000104",
    "display" : "PREFEITURA MUNICIPAL DE CONTENDA"
  },
  {
    "code" : "01614343000109",
    "display" : "PREFEITURA MUNICIPAL DE MANFRINOPOLIS"
  },
  {
    "code" : "45212008000150",
    "display" : "PREFEITURA MUNICIPAL DE ROSEIRA"
  },
  {
    "code" : "12262739000150",
    "display" : "PREFEITURA MUNICIPAL DE JOAQUIM GOMES"
  },
  {
    "code" : "87612974000104",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DAS MISSOES"
  },
  {
    "code" : "04391512000420",
    "display" : "PREFEITURA MUNICIPAL DE COLORADO DO OESTE"
  },
  {
    "code" : "07414931000185",
    "display" : "PREF M PENAFORTE"
  },
  {
    "code" : "46608063000126",
    "display" : "PREFEITURA MUNICIPAL DE POLONI"
  },
  {
    "code" : "24950461000193",
    "display" : "PREFEITURA MUNICIPAL DE JURUENA"
  },
  {
    "code" : "65712648000136",
    "display" : "PREFEITURA MUNICIPAL DE EMBAUBA"
  },
  {
    "code" : "28812972000361",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE BOM JESUS DO ITABAPOANA"
  },
  {
    "code" : "28579308000152",
    "display" : "SINDICATO DOS EMPREGADOS NO COMERCIO DE BARRA DO PIRAI"
  },
  {
    "code" : "32354011000166",
    "display" : "FUNDACAO EDUCACIONAL DOM ANDRE ARCOVERDE"
  },
  {
    "code" : "11885839000170",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ARARUAMA"
  },
  {
    "code" : "14197768000101",
    "display" : "MUNICIPIO DE BREJOES"
  },
  {
    "code" : "00529443000174",
    "display" : "OBRAS SOCIAIS DA DIOC DE R BRANCO HOSPITAL SANTA JULIANA"
  },
  {
    "code" : "18297226000161",
    "display" : "PREFEITURA MUNICIPAL DE DOM SILVERIO"
  },
  {
    "code" : "19382647000153",
    "display" : "PREFEITURA MUNICIPAL DE GUARACIABA"
  },
  {
    "code" : "12461653000157",
    "display" : "PREF M POTIRETAMA"
  },
  {
    "code" : "12081691000184",
    "display" : "PREFEITURA MUNICIPAL DE CAROLINA"
  },
  {
    "code" : "06460026000107",
    "display" : "PREFEITURA MUNICIPAL DE LAGO DO JUNCO MARANHAO"
  },
  {
    "code" : "01613377000189",
    "display" : "PREFEITURA MUNICIPAL DE PONTO DOS VOLANTES"
  },
  {
    "code" : "24858102000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "18259390000184",
    "display" : "PRFEITURA MUNICIPAL DE INDIANOPOLIS"
  },
  {
    "code" : "10355457000172",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE JOAQUIM NABUCO"
  },
  {
    "code" : "16945990000170",
    "display" : "PREFEITURA MUNICIPAL DE FREI INOCENCIO"
  },
  {
    "code" : "18363945000133",
    "display" : "PREFEITURA MUNICIPAL DE BONFIM"
  },
  {
    "code" : "18303206000156",
    "display" : "PREFEITURA MUNICIPAL DE MATERLANDIA"
  },
  {
    "code" : "44553790000108",
    "display" : "PREFEITURA MUNICIPAL DE BALBINOS"
  },
  {
    "code" : "10599648000180",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE JOAO ALFREDO"
  },
  {
    "code" : "01335363000140",
    "display" : "PREFEITURA MUNICIPAL DE DIORAMA"
  },
  {
    "code" : "11520287000105",
    "display" : "PREFEITURA MUNICIPAL DE EDEALINA"
  },
  {
    "code" : "11389387000136",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CARDOSO MOREIRA"
  },
  {
    "code" : "46552253000179",
    "display" : "UN DIAGNOSTICOS LTDA"
  },
  {
    "code" : "28741098000157",
    "display" : "PREFEITURA MUNICIPAL DE SILVA JARDIM"
  },
  {
    "code" : "14060602000149",
    "display" : "MUNICIPIO DE SAO GONCALO DOS CAMPOS"
  },
  {
    "code" : "13097050000180",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ESTANCIA"
  },
  {
    "code" : "13112222000148",
    "display" : "PREFEITURA MUNICIPAL DE PACATUBA"
  },
  {
    "code" : "05360520000129",
    "display" : "FISIONORTE FISIOTERAPIA E ESTETICA LTDA"
  },
  {
    "code" : "33734922000181",
    "display" : "ASSOCIACAO DE PAIS E AMIGOS DOS EXCEPCIONAIS RJ BENFICA"
  },
  {
    "code" : "12250684000169",
    "display" : "PREFEITURA MUNICIPAL DE CARNEIROS"
  },
  {
    "code" : "01698816000101",
    "display" : "ODONTO SERV 731 SERVICOS ODONTOLOGICOS LTDA"
  },
  {
    "code" : "07735541000107",
    "display" : "PREFEITURA MUNICIPAL DE UBAJARA"
  },
  {
    "code" : "46523288000180",
    "display" : "PREFEITURA MUNICIPAL DE BIRITIBA MIRIM"
  },
  {
    "code" : "04243978000135",
    "display" : "UNIDADE DE SUPORTE BASICO TERRESTRE"
  },
  {
    "code" : "08095283000104",
    "display" : "PREFEITURA MUNICIPAL DE JUCURUTU"
  },
  {
    "code" : "01612343000170",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE RIACHAO DO BACAMARTE"
  },
  {
    "code" : "12226197000160",
    "display" : "PREFEITURA MUNICIPAL DE INHAPI"
  },
  {
    "code" : "39260120000163",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE DE SAO GONCALO"
  },
  {
    "code" : "46694147000120",
    "display" : "NUCLEO DE CONTROLE DE ENDEMIAS DE IGARATA"
  },
  {
    "code" : "45351749000111",
    "display" : "PREFEITURA MUNICIPAL DE ORLANDIA"
  },
  {
    "code" : "01619323000120",
    "display" : "PREFEITURA MUNICIPAL DE FERNANDES PINHEIRO"
  },
  {
    "code" : "88488358000156",
    "display" : "POLO ACADEMIA DA SAUDE"
  },
  {
    "code" : "89658025000190",
    "display" : "PREFEITURA MUNICIPAL DE SALTO DO JACUI"
  },
  {
    "code" : "04229729000195",
    "display" : "PREFEITURA MUNICIPAL DE SAO PEDRO DAS MISSOES"
  },
  {
    "code" : "17730011000120",
    "display" : "PREFEITURA MUNICIPAL DE ARGIRITA"
  },
  {
    "code" : "13657937000186",
    "display" : "MUNICIPIO DE JUSSARI"
  },
  {
    "code" : "13654421000188",
    "display" : "MUNICIPIO DE ANGICAL"
  },
  {
    "code" : "18684217000123",
    "display" : "PREFEITURA MUNICIPAL DE BOM JARDIM DE MINAS"
  },
  {
    "code" : "17894072000122",
    "display" : "PREFEITURA MUNICIPAL DE IBIRACI"
  },
  {
    "code" : "04859814000137",
    "display" : "SAUDE BRB CAIXA DE ASSISTENCIA"
  },
  {
    "code" : "22855142000173",
    "display" : "PREFEITURA MUNICIPAL DE MACHADINHO DO OESTE"
  },
  {
    "code" : "35445527000104",
    "display" : "PREFEITURA MUNICIPAL DE QUIXABA"
  },
  {
    "code" : "14885499000176",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE DE CANOAS"
  },
  {
    "code" : "73622672000102",
    "display" : "LABOSERV EXAMES DE LABORATORIO LTDA"
  },
  {
    "code" : "03978105000299",
    "display" : "AUDIO DIAGNOSTICO E REABILITACAO DA COMUNICACAO LTDA"
  },
  {
    "code" : "13124052000111",
    "display" : "MUNICIPIO DE LAGARTO"
  },
  {
    "code" : "28756146000180",
    "display" : "ASPAS ACAO SOCIAL PAULO VI"
  },
  {
    "code" : "44437820000110",
    "display" : "PREFEITURA MUNICIPAL DE LAVINIA"
  },
  {
    "code" : "13113063000104",
    "display" : "PREFEITURA MUNICIPAL DE ITABI"
  },
  {
    "code" : "15943434000100",
    "display" : "PREFEITURA MUNICIPAL DE RIBEIRAOZINHO"
  },
  {
    "code" : "13109756000115",
    "display" : "PREFEITURA MUNICIPAL DE ROSARIO DO CATETE"
  },
  {
    "code" : "13107453000163",
    "display" : "PREFEITURA MUNICIPAL DE SALGADO"
  },
  {
    "code" : "13098942000104",
    "display" : "PREFEITURA MUNICIPAL DE SANTA LUZIA DO ITANHY"
  },
  {
    "code" : "08788903000190",
    "display" : "PREFEITURA MUNICIPAL DE PILOEZINHO"
  },
  {
    "code" : "84306661000130",
    "display" : "PREFEITURA MUNICIPAL DE PORTO ACRE"
  },
  {
    "code" : "02070720000159",
    "display" : "PREFEITURA MUNICIPAL DE MIRANORTE"
  },
  {
    "code" : "01612150000119",
    "display" : "PREFEITURA MUNICIPAL DE JUMIRIM"
  },
  {
    "code" : "18114249000193",
    "display" : "PREFEITURA MUNICIPAL DE CAPARAO"
  },
  {
    "code" : "13763479000160",
    "display" : "MUNICIPIO DE IRAJUBA"
  },
  {
    "code" : "06554893000101",
    "display" : "PM DE PIMENTEIRAS"
  },
  {
    "code" : "71989982000134",
    "display" : "PREFEITURA MUNICIPAL DE NOVA EUROPA"
  },
  {
    "code" : "45355914000103",
    "display" : "PREFEITURA MUNICIPAL DE RIBEIRAO BONITO"
  },
  {
    "code" : "18028829000168",
    "display" : "PREFEITURA MUNICIPAL DE INCONFIDENTES"
  },
  {
    "code" : "46446696000185",
    "display" : "PREFEITURA MUNICIPAL DE VINHEDO"
  },
  {
    "code" : "13827019000158",
    "display" : "MUNICIPIO DE DOM MACEDO COSTA"
  },
  {
    "code" : "83026781000110",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO CEDRO"
  },
  {
    "code" : "25224304000163",
    "display" : "PREFEITURA MUNICIPAL DE ICARAI DE MINAS"
  },
  {
    "code" : "18315200000107",
    "display" : "PREFEITURA MUNICIPAL DE CONCEICAO DO PARA"
  },
  {
    "code" : "55983670000167",
    "display" : "ASSOCIACAO DE ENSINO DE RIBEIRAO PRETO"
  },
  {
    "code" : "01612541000133",
    "display" : "PREFEITURA MUNICIPAL DE LAGO DOS RODRIGUES"
  },
  {
    "code" : "44723765000125",
    "display" : "PREFEITURA MUNICIPAL DE MOMBUCA"
  },
  {
    "code" : "10348050000118",
    "display" : "MUNICIPIO DE SOLIDAO"
  },
  {
    "code" : "08168775000182",
    "display" : "PREFEITURA MUNICIPAL DE TIBAU DO SUL"
  },
  {
    "code" : "08348963000192",
    "display" : "PREFEITURA MUNICIPAL DE UMARIZAL"
  },
  {
    "code" : "88437926000190",
    "display" : "PREFEITURA MUNICIPAL DE CONDOR"
  },
  {
    "code" : "24301475000186",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CRUZ"
  },
  {
    "code" : "13715057000119",
    "display" : "MUNICIPIO DE IBITITA"
  },
  {
    "code" : "02372388000187",
    "display" : "SMS DE BOQUEIRAO DO PIAUI"
  },
  {
    "code" : "01612569000170",
    "display" : "PM CAPITAO GERVASIO OLIVEIRA"
  },
  {
    "code" : "02439878000153",
    "display" : "PREFEITURA MUNICIPAL DE COCAL DE TELHA"
  },
  {
    "code" : "06235006000124",
    "display" : "PREFEITURA MUNICIPAL DE CEDRAL"
  },
  {
    "code" : "07598618000144",
    "display" : "PREFEITURA MUNICIPAL DE COREAU"
  },
  {
    "code" : "08153819000109",
    "display" : "PREFEITURA MUNICIPAL DE RODOLFO FERNANDES"
  },
  {
    "code" : "76205715000142",
    "display" : "PREFEITURA MUNICIPAL DE SANTA IZABEL DO OESTE"
  },
  {
    "code" : "95684544000126",
    "display" : "MUNICIPIO DE SANTA MARIA DO OESTE"
  },
  {
    "code" : "95641916000137",
    "display" : "PM DE SANTA MONICA"
  },
  {
    "code" : "75392019000120",
    "display" : "MUNICIPIO DE SANTA MARIANA"
  },
  {
    "code" : "76235746000146",
    "display" : "PREFEITURA MUNICIPAL DE SANTA AMELIA"
  },
  {
    "code" : "75462820000102",
    "display" : "PM DE SANTA CRUZ DE MONTE CASTELO"
  },
  {
    "code" : "78092293000171",
    "display" : "PREFEITURA MUNICIPAL DE SANTA INES"
  },
  {
    "code" : "77356665000167",
    "display" : "PREF MUNIC DE FRANCISCO ALVES"
  },
  {
    "code" : "01603719000180",
    "display" : "PREFEITURA MUNICIPAL DE FOZ DO JORDAO"
  },
  {
    "code" : "95640652000105",
    "display" : "MUNICIPIO DE CAFEZAL DO SUL"
  },
  {
    "code" : "33646720000188",
    "display" : "INSTITUTO METODISTA DE ACAO SOCIAL"
  },
  {
    "code" : "11457129000140",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "15845365000275",
    "display" : "PREFEITURA MUNICIPAL DE SANTA LUZIA DOESTE"
  },
  {
    "code" : "13128863000190",
    "display" : "MUNICIPIO DE BARRA DOS COQUEIROS"
  },
  {
    "code" : "75829416000116",
    "display" : "MUNICIPIO DE RANCHO ALEGRE"
  },
  {
    "code" : "01612333000134",
    "display" : "PREFEITURA MUNICIPAL DE SAO DOMINGOS DO AZEITAO"
  },
  {
    "code" : "42420539000140",
    "display" : "NKB RIO S A"
  },
  {
    "code" : "23706468000100",
    "display" : "LABORATORIO LOUIS PASTEUR PATOLOGIA CLINICA LTDA"
  },
  {
    "code" : "01612698000169",
    "display" : "UNIDADE BASICA DE SAUDE JOAO BATISTA DELL OSBEL"
  },
  {
    "code" : "05000601000118",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE LAGARTO"
  },
  {
    "code" : "01609402000150",
    "display" : "MUNICIPIO DE JARI"
  },
  {
    "code" : "88227756000119",
    "display" : "MUNICIPIO DE JULIO DE CASTILHOS"
  },
  {
    "code" : "07598642000183",
    "display" : "PREFEITURA MUNICIPAL DE SENADOR SA"
  },
  {
    "code" : "01612562000159",
    "display" : "PREFEITURA MUNICIPAL DE ALVORADA DO GURGUEIA"
  },
  {
    "code" : "11332661000130",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE JOCA CLAUDINO"
  },
  {
    "code" : "02021208000112",
    "display" : "FUNDACAO DE SAUDE DE ERICO CARDOSO"
  },
  {
    "code" : "13714142000162",
    "display" : "MUNICIPIO DE CAFARNAUM"
  },
  {
    "code" : "13785670000102",
    "display" : "MUNICIPIO DE LAJEDAO"
  },
  {
    "code" : "13808936000195",
    "display" : "PREFEITURA MUNICIPAL DE CIPO"
  },
  {
    "code" : "00454686000190",
    "display" : "LAPAC LA LABORATORIO DE PATOLOGIA CLINICA"
  },
  {
    "code" : "00510909000190",
    "display" : "UNIMED BRASILIA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "16416125000137",
    "display" : "MUNICIPIO DE FEIRA DA MATA"
  },
  {
    "code" : "02498255000151",
    "display" : "CEON CENTRO ONCOLOGICO LTDA"
  },
  {
    "code" : "27165646000185",
    "display" : "PREFEITURA MUNICIPAL DE ICONHA"
  },
  {
    "code" : "27104363000123",
    "display" : "PREFEITURA MUNICIPAL DE ITARANA"
  },
  {
    "code" : "01724375000167",
    "display" : "SMS DE FLORES DO PIAUI"
  },
  {
    "code" : "12989364000125",
    "display" : "LABORATORIO FLEURY LTDA"
  },
  {
    "code" : "04628046000100",
    "display" : "PREFEITURA MUNICIPAL DE CAAPIRANGA"
  },
  {
    "code" : "00413450000106",
    "display" : "LABORATORIO PASTEUR PATOLOGIA CLINICA SC LTDA"
  },
  {
    "code" : "69128858000132",
    "display" : "LIFE SYSTEM SERV MEDICOS AMBULATORIAIS E DIAGNOSTICO LTDA"
  },
  {
    "code" : "51455087000122",
    "display" : "PREFEITURA MUNICIPAL DE VARGEM GRANDE PAULISTA"
  },
  {
    "code" : "01612668000152",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS DAS SELVAS"
  },
  {
    "code" : "09169568000105",
    "display" : "MAX SAUDE SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "14263859000106",
    "display" : "MUNICIPIO DE RIO DE CONTAS"
  },
  {
    "code" : "12465010000181",
    "display" : "PREFEITURA MUNICIPAL DE MULUNGU DO MORRO"
  },
  {
    "code" : "04932216000146",
    "display" : "FUNDACAO VALE DO TROMBETAS"
  },
  {
    "code" : "05753610000180",
    "display" : "OFTALPRIMOS SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "11757032000152",
    "display" : "PREFEITURA MUNICIPAL DE ALAGOINHA"
  },
  {
    "code" : "14217350000119",
    "display" : "PREFEITURA MUNICIPAL DE RODELAS"
  },
  {
    "code" : "13112875000127",
    "display" : "PREFEITURA MUNICIPAL DE GRACCHO CARDOSO"
  },
  {
    "code" : "87613204000186",
    "display" : "MUNICIPIO DE RODEIO BONIITO"
  },
  {
    "code" : "04213687000102",
    "display" : "PREFEITURA MUNICIPAL DE COLNIZA"
  },
  {
    "code" : "00006037000127",
    "display" : "UNIMED DE TATUI COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "18334284000118",
    "display" : "PREFEITURA MUNICIPAL DE CORREGO NOVO"
  },
  {
    "code" : "01772067000107",
    "display" : "ASSOCIACAO DE APOIO E SOLIDARIEDADE"
  },
  {
    "code" : "01612744000120",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13606702000165",
    "display" : "MUNICIPIO DE AGUA FRIA"
  },
  {
    "code" : "11642796000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CICERO DANTAS"
  },
  {
    "code" : "08940702000167",
    "display" : "PREFEITURA MUNICIPAL DE BOA VENTURA"
  },
  {
    "code" : "78956513000168",
    "display" : "AUTARQUIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01649929000109",
    "display" : "NETTO LYRA LTDA"
  },
  {
    "code" : "08122657000133",
    "display" : "PREFEITURA MUNICIPAL DE PENDENCIAS"
  },
  {
    "code" : "08114514000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO BENTO DO NORTE"
  },
  {
    "code" : "01625984000169",
    "display" : "PREFEITURA MUNICIPAL DE CHAPADA DE AREIA"
  },
  {
    "code" : "24851503000139",
    "display" : "PREFEITURA MUNICIPAL DE SANTA ROSA DO TOCANTINS"
  },
  {
    "code" : "46634424000109",
    "display" : "MUNICIPIO DE BARAO DE ANTONINA"
  },
  {
    "code" : "57263949000100",
    "display" : "PREFEITURA MUNICIPAL DE IARAS"
  },
  {
    "code" : "06554109000157",
    "display" : "SMS JERUMENHA"
  },
  {
    "code" : "04056206000275",
    "display" : "PREFEITURA MUNICIPAL DE ALTO ALEGRE"
  },
  {
    "code" : "00578976000146",
    "display" : "ONCOTECH ONCOLOGIA LTDA"
  },
  {
    "code" : "44440121000120",
    "display" : "PREFEITURA MUNICIPAL DE ALTO ALEGRE"
  },
  {
    "code" : "44447944000187",
    "display" : "PREFEITURA MUNICIPAL DE BENTO DE ABREU"
  },
  {
    "code" : "06553846000135",
    "display" : "PM DE SAO JULIAO"
  },
  {
    "code" : "02963537000182",
    "display" : "SMS ANTONIO ALMEIDA"
  },
  {
    "code" : "66229626000182",
    "display" : "PREFEITURA MUNICIPAL DE ENTRE FOLHAS"
  },
  {
    "code" : "02765390000116",
    "display" : "MUNICIPIO DE SAO LOURENCO DO PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "03501558000149",
    "display" : "PREFEITURA MUNICIPAL DE RIO NEGRO"
  },
  {
    "code" : "01367788000131",
    "display" : "PREFEITURA MUNICIPAL DE RESERVA DO CABACAL"
  },
  {
    "code" : "45671120000159",
    "display" : "MUNICIPIO DE DOIS CORREGOS"
  },
  {
    "code" : "75771261000104",
    "display" : "MUNICIPIO DE BOM SUCESSO"
  },
  {
    "code" : "95991071000100",
    "display" : "MUNICIPIO DE RIO RUFINO"
  },
  {
    "code" : "63761985000198",
    "display" : "MUNICIPIO DE MONTE NEGRO"
  },
  {
    "code" : "08110439000189",
    "display" : "MUNICIPIO DE SANTANA DO MATOS"
  },
  {
    "code" : "35634435000172",
    "display" : "MUNICIPIO DE PARICONHA"
  },
  {
    "code" : "43008291000177",
    "display" : "MUNICIPIO DE ADAMANTINA"
  },
  {
    "code" : "08872459000197",
    "display" : "PREFEITURA MUNICIPAL DE OURO VELHO"
  },
  {
    "code" : "46634267000131",
    "display" : "MUNICIPIO DE GUAREI"
  },
  {
    "code" : "41611716000102",
    "display" : "MUNICIPIO DE BEQUIMAO"
  },
  {
    "code" : "02577421000105",
    "display" : "MUNICIPIO NOSSA SENHORA DOS REMEDIORS SECRETARIA MUNICIPAL"
  },
  {
    "code" : "89030639000123",
    "display" : "MUNICIPCIO DE LIBERATO SALZANO"
  },
  {
    "code" : "13452958000165",
    "display" : "MUNICIPIO DE SITIO DO QUINTO"
  },
  {
    "code" : "08145153000139",
    "display" : "MUNICIPIO DE PASSAGEM"
  },
  {
    "code" : "10462497000113",
    "display" : "PREFEITURA MUNICIPAL DE VICOSA DO CEARA"
  },
  {
    "code" : "01994324000155",
    "display" : "EDUARDO SILVA LIMA LTDA"
  },
  {
    "code" : "14504377000192",
    "display" : "CONJUNTO PENAL DE FEIRA DE SANTANA"
  },
  {
    "code" : "06477822000144",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE BARAO DE GRAJAU"
  },
  {
    "code" : "59058131000172",
    "display" : "PREFEITURA MUNICIPAL DE SAO LOURENCO DA SERRA"
  },
  {
    "code" : "61922845000129",
    "display" : "SANTAMALIA SAUDE SA"
  },
  {
    "code" : "00621525000144",
    "display" : "SMS DE REGENERACAO"
  },
  {
    "code" : "01614862000177",
    "display" : "PREFEITURA MUNICIPAL DE CORREGO FUNDO"
  },
  {
    "code" : "03162872000144",
    "display" : "PREFEITURA MUNICIPAL DE POCONE"
  },
  {
    "code" : "01612347000158",
    "display" : "PREFEITURA MUNICIPAL DE BELA VISTA DO MARANHAO"
  },
  {
    "code" : "06140404000167",
    "display" : "PREFEITURA MUNICIPAL DE FORTUNA"
  },
  {
    "code" : "18338251000146",
    "display" : "PREFEITURA MUNICIPAL DE RIO PRETO"
  },
  {
    "code" : "91566877000108",
    "display" : "PREFEITURA MUNICIPAL DE VISTA ALEGRE DO PRATA"
  },
  {
    "code" : "88201298000149",
    "display" : "PREFEITURA MUNICIPAL DE LAVRAS DO SUL"
  },
  {
    "code" : "18675959000192",
    "display" : "PREFEITURA MUNICIPAL DE CACHOEIRA DE MINAS"
  },
  {
    "code" : "17888116000101",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DO JACARE"
  },
  {
    "code" : "01612638000146",
    "display" : "PREFEITURA MUNICIPAL DE CARAUBAS"
  },
  {
    "code" : "00832591000163",
    "display" : "CEDIC CENTRO ESPEC EM DIAGNOSTICOS CLINICOS SC MEDICAL LTDA"
  },
  {
    "code" : "87613568000166",
    "display" : "PREFEITURA MUNICIPAL DE PAIM FILHO"
  },
  {
    "code" : "60975737000151",
    "display" : "SOCIEDADE BENEFICENTE SAO CAMILO"
  },
  {
    "code" : "11097375000138",
    "display" : "PREFEITURA MUNICIPAL DE MACHADOS"
  },
  {
    "code" : "10193332000193",
    "display" : "PREFEITURA MUNICIPAL DE MARAIAL"
  },
  {
    "code" : "02739753000149",
    "display" : "PREFEITURA MUNICIPAL DE ITAPORA"
  },
  {
    "code" : "31796097000114",
    "display" : "MUNICIPIO DE LARANJA DA TERRA"
  },
  {
    "code" : "80869621000145",
    "display" : "PM CAMPO BONITO"
  },
  {
    "code" : "08637399000128",
    "display" : "PREFEITURA MUNICIPAL DE ITAPISSUMA"
  },
  {
    "code" : "01417029000136",
    "display" : "CANTINA IRMAO IAGO 1"
  },
  {
    "code" : "10800021000145",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BOM CONSELHO"
  },
  {
    "code" : "10186138000180",
    "display" : "PREFEITURA MUNICIPAL DE CATENDE"
  },
  {
    "code" : "40817926000199",
    "display" : "PERNAMBUCO DISTRITO ESTADUAL DE FERNANDO DE NORONHA"
  },
  {
    "code" : "11361870000102",
    "display" : "MUNICIPIO DE FERREIROS"
  },
  {
    "code" : "64614381000181",
    "display" : "PREFEITURA MUNICIPAL DE PEDRINHAS PAULISTA"
  },
  {
    "code" : "44563575000198",
    "display" : "PREFEITURA MUNICIPAL DE CHAVANTES"
  },
  {
    "code" : "33796681000103",
    "display" : "ASSOCIACAO HOSPITALEIRA DE ASSISTENCIA SOCIAL"
  },
  {
    "code" : "17906314000150",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO RIO VERDE"
  },
  {
    "code" : "14205686000161",
    "display" : "MUNICIPIO DE JITAUNA"
  },
  {
    "code" : "66499658000106",
    "display" : "ANGIOCORPORE INSTITUTO DE MEDICINA CARDIOVASCULAR LTDA"
  },
  {
    "code" : "27744184000150",
    "display" : "MUNICIPIO DE JAGUARE"
  },
  {
    "code" : "13813887000189",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE AMERICA DOURADA"
  },
  {
    "code" : "15403041000104",
    "display" : "CENTRAL DE REGULACAO"
  },
  {
    "code" : "03501533000145",
    "display" : "REGULACAO ASSISTENCIAL"
  },
  {
    "code" : "01612592000165",
    "display" : "SMS DE NOSSA SENHORA DE NAZARE"
  },
  {
    "code" : "13883996000172",
    "display" : "MUNICIPIO DE CORACAO DE MARIA"
  },
  {
    "code" : "13910690000168",
    "display" : "MUNICIPIO DE UBAIRA"
  },
  {
    "code" : "08678243000195",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CEZARINA"
  },
  {
    "code" : "02215747000192",
    "display" : "MUNICIPIO DE CAMPINORTE"
  },
  {
    "code" : "03013447000193",
    "display" : "PATLAB PATOLOGIA CIRURGICA E CITOPATOLOGIA S C LTDA EPP"
  },
  {
    "code" : "01710832000164",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SUSSUAPARA"
  },
  {
    "code" : "00933730000145",
    "display" : "SMS DE ISAIAS COELHO"
  },
  {
    "code" : "02406316000103",
    "display" : "SMS DE JATOBA DO PIAUI"
  },
  {
    "code" : "11319375000135",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ARNEIROZ"
  },
  {
    "code" : "08086225000114",
    "display" : "MUNICIPIO DE EQUADOR"
  },
  {
    "code" : "11902878000139",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "12306877000194",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "06554760000127",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "54787338000164",
    "display" : "CENTRHO HEMATOLOGIA E HEMOTERAPIA DE MOGI DAS CRUZES LTDA"
  },
  {
    "code" : "12332961000182",
    "display" : "PREFEITURA MUNICIPAL DE IBATEGUARA"
  },
  {
    "code" : "07057081000105",
    "display" : "ASSO VOLUNT APOIO PORT T MENTAIS ESTADO SERGIPE"
  },
  {
    "code" : "17935388000115",
    "display" : "PREFEITURA MUNICIPAL DE CAREACU"
  },
  {
    "code" : "76965789000187",
    "display" : "PREFEITURA MUNICIPAL DE CARLOPOLIS"
  },
  {
    "code" : "76282672000107",
    "display" : "PREFEITURA MUNICIPAL DE OURIZONA"
  },
  {
    "code" : "17735754000192",
    "display" : "PREFEITURA MUNICIPAL DE RECREIO"
  },
  {
    "code" : "04285896000153",
    "display" : "MUNICIPIO DE JUTAI"
  },
  {
    "code" : "04628608000116",
    "display" : "PREFEITURA MUNICIPAL DE TONANTINS"
  },
  {
    "code" : "18083071000160",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE FELISBURGO"
  },
  {
    "code" : "13856372000166",
    "display" : "MUNICIPIO DE CAATIBA"
  },
  {
    "code" : "13670658000152",
    "display" : "MUNICIPIO DE BARRA DA ESTIVA"
  },
  {
    "code" : "12237038000161",
    "display" : "PREFEITURA MUNICIPAL DE MINADOR DO NEGRAO"
  },
  {
    "code" : "01998335000103",
    "display" : "PREFEITURA MUNICIAPL DE PARANHOS"
  },
  {
    "code" : "67360362000164",
    "display" : "PREFEITURA MUNICIPAL DE ITAOCA"
  },
  {
    "code" : "45741527000105",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO DA GRAMA"
  },
  {
    "code" : "45139482000101",
    "display" : "PREFEITURA MUNICIPAL DE TURMALINA"
  },
  {
    "code" : "65708786000141",
    "display" : "PREFFEITURA MUNICIPAL DE UBARANA"
  },
  {
    "code" : "23563067000130",
    "display" : "PREF M EUSEBIO"
  },
  {
    "code" : "41563628000182",
    "display" : "PREFEITURA M DE ITAITINGA"
  },
  {
    "code" : "01603707000155",
    "display" : "PREF MUN CABECEIRA GRANDE"
  },
  {
    "code" : "18125153000120",
    "display" : "PREF MUN DE FORMOSO"
  },
  {
    "code" : "18402552000191",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO GOIABAL"
  },
  {
    "code" : "18307504000114",
    "display" : "PREFEITURA MUNICIPAL DE SENHORA DO PORTO"
  },
  {
    "code" : "08865644000154",
    "display" : "PREFEITURA MUNICIPAL DE CAAPORA"
  },
  {
    "code" : "07135719000189",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PALMEIRA DOS INDIOS"
  },
  {
    "code" : "08158669000118",
    "display" : "MUNICIPIO DE CORONEL EZEQUIEL"
  },
  {
    "code" : "04858692000164",
    "display" : "SINDICATO T R CAPANEMA"
  },
  {
    "code" : "91103127000191",
    "display" : "TRES CACHOEIRAS PREFEITURA MUNICIPAL"
  },
  {
    "code" : "93317998000133",
    "display" : "UNIDADE SANITARIA"
  },
  {
    "code" : "92399112000185",
    "display" : "PREFEITURA MUNICIPAL DE TRES PALMEIRAS"
  },
  {
    "code" : "76279967000116",
    "display" : "PM DE ALTO PARANA"
  },
  {
    "code" : "13817804000120",
    "display" : "MUNICIPIO DE CANAVIEIRAS"
  },
  {
    "code" : "18313015000175",
    "display" : "PREFEITURA MUNICIPAL DE ITAGUARA"
  },
  {
    "code" : "05058441000753",
    "display" : "SECRETARIA MUNICIPAL DE ANANINDEUA"
  },
  {
    "code" : "09277278000185",
    "display" : "FUNDACAO FRANCISCO MASCARENHAS"
  },
  {
    "code" : "05281738000198",
    "display" : "PREFEITURA MUNICIPAL DE COELHO NETO"
  },
  {
    "code" : "92457217000143",
    "display" : "PREFEITURA MUNICIPAL DE SILVEIRA MARTINS"
  },
  {
    "code" : "04203896000167",
    "display" : "PREFEITURA MUNICIPAL DE ROLADOR"
  },
  {
    "code" : "20920617000132",
    "display" : "PREFEITURA MUNICIPAL DE MEDEIROS"
  },
  {
    "code" : "66229584000180",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA DE MINAS"
  },
  {
    "code" : "18094847000148",
    "display" : "PREFEITURA MUNICIPAL DE RESSAQUINHA"
  },
  {
    "code" : "03375811000165",
    "display" : "SMS DE RIBEIRO GONCALVES"
  },
  {
    "code" : "92123918000146",
    "display" : "PREFEITURA MUNICIPAL DE VALE REAL"
  },
  {
    "code" : "82951229000176",
    "display" : "PENITENCIARIA MASCULINA DO VALE DO ITAJAI"
  },
  {
    "code" : "95995130000118",
    "display" : "MUNICIPIO DE VARGEM"
  },
  {
    "code" : "03043161000150",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE GUARIBAS"
  },
  {
    "code" : "01612602000162",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01614599000116",
    "display" : "PREFEITURA MUNICIPAL DE INDAIABIRA"
  },
  {
    "code" : "01134808000124",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ITAPACI"
  },
  {
    "code" : "55755862000116",
    "display" : "ASSOCIACAO AMOREXIGENTE DE ARACATUBA"
  },
  {
    "code" : "01612781000138",
    "display" : "ACADEMIA DE SAUDE SANTIAGO"
  },
  {
    "code" : "04218263000122",
    "display" : "TELESSAUDE CANUDOS DO VALE"
  },
  {
    "code" : "76105600000186",
    "display" : "MUNICIPIO DE CAMPINA GRANDE DO SUL"
  },
  {
    "code" : "10711980000194",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE NOVA ANDRADINA MS"
  },
  {
    "code" : "05266565000139",
    "display" : "SMS DE CAJUEIRO DA PRAIA"
  },
  {
    "code" : "02419781000189",
    "display" : "SMS PORTO"
  },
  {
    "code" : "02215275000178",
    "display" : "MUNICIPIO DE MINACU"
  },
  {
    "code" : "08778284000153",
    "display" : "SECRETARIA DE ESTADO DA CIDADANIA E ADM PENETENCIARIA"
  },
  {
    "code" : "01613339000126",
    "display" : "PREFEITURA MUNICIPAL DE VIEIROPOLIS"
  },
  {
    "code" : "06019491000107",
    "display" : "PREFEITURA MUNICIPAL DE SAO MATEUS DO MARANHAO"
  },
  {
    "code" : "77817054000179",
    "display" : "UNIDADE DE SAUDE PSF V AMPERE"
  },
  {
    "code" : "00179531000193",
    "display" : "PREFEITURA MUNICIPAL DE VERA"
  },
  {
    "code" : "11040896000159",
    "display" : "PREFEITURA MUNICIPAL DE IPUBI"
  },
  {
    "code" : "76167725000130",
    "display" : "MUNICIPIO DE CURIUVA"
  },
  {
    "code" : "45184066000117",
    "display" : "POLICLIN S A SERVICOS MEDICOS HOSPITALARES"
  },
  {
    "code" : "01612372000131",
    "display" : "PREFEITURAL MUNICIPAL DE CURRAL DE CIMA"
  },
  {
    "code" : "37388295000125",
    "display" : "MUNICIPIO DE PROFESSOR JAMIL"
  },
  {
    "code" : "51261014000108",
    "display" : "DENTAL CENTER SERVICOS ODONTOLOGICOS LTDA"
  },
  {
    "code" : "01665052000140",
    "display" : "STA HOSPITALAR S C LTDA"
  },
  {
    "code" : "03964561000107",
    "display" : "FERRAZ TORRES FLORENCIO LTDA"
  },
  {
    "code" : "52854775000128",
    "display" : "UNIDADE BASICA DE SAUDE DE VISTA ALEGRE DO ALTO"
  },
  {
    "code" : "76950070000172",
    "display" : "PREFEITURA MUNICIPAL DE CAMPINA DA LAGOA"
  },
  {
    "code" : "11307617000170",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE NOVA CRIXAS"
  },
  {
    "code" : "14694517000132",
    "display" : "MUNICIPIO DE WAGNER"
  },
  {
    "code" : "46200846000176",
    "display" : "PREFEITURA MUNICIPAL DE LENCOIS PAULISTA"
  },
  {
    "code" : "01612497000161",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CRUZ DE SALINAS"
  },
  {
    "code" : "18449173000157",
    "display" : "PREFEITURA MUNICIPAL DE COMENDADOR GOMES"
  },
  {
    "code" : "12200333000143",
    "display" : "PREFEITURA MUNICIPAL DE SATUBA"
  },
  {
    "code" : "01696914000100",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE MASSAPE DO PIAUI"
  },
  {
    "code" : "07181338000136",
    "display" : "SMS DE SIMOES"
  },
  {
    "code" : "03287237000193",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "10766129000169",
    "display" : "MUNICIPIO DE CAMOCIM DE SAO FELIX"
  },
  {
    "code" : "12200325000105",
    "display" : "MUNICIPIO DE COQUEIRO SECO"
  },
  {
    "code" : "12236873000187",
    "display" : "PREFEITURA MUNICIPAL DE MARIBONDO"
  },
  {
    "code" : "12226205000179",
    "display" : "PREFEITURA MUNICIPAL DE MATA GRANDE"
  },
  {
    "code" : "12342663000173",
    "display" : "PREFEITURA MUNICIPAL DE MATRIZ DE CAMARAGIBE"
  },
  {
    "code" : "12198701000166",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO GRANDE"
  },
  {
    "code" : "17952508000192",
    "display" : "PREFEITURA MUNICIPAL DE ARANTINA"
  },
  {
    "code" : "18094771000150",
    "display" : "PREFEITURA MUNICIPAL DE BIAS FORTES"
  },
  {
    "code" : "17722935000184",
    "display" : "PREFEITURA MUNICIPAL DE BICAS"
  },
  {
    "code" : "18409201000102",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO JACURI"
  },
  {
    "code" : "18301044000117",
    "display" : "PREFMUNDE MOEMA"
  },
  {
    "code" : "18291377000102",
    "display" : "MUNICIPIO DE CARMO DO CAJURU"
  },
  {
    "code" : "18306654000103",
    "display" : "PREFEITURA MUNICIPAL DE JAPARAIBA"
  },
  {
    "code" : "17706656000127",
    "display" : "PREFEITURA MUNICIPAL DE DONA EUZEBIA"
  },
  {
    "code" : "17710096000184",
    "display" : "PREFEITURA MUNICIPAL DE ESTRELA DALVA"
  },
  {
    "code" : "18363960000181",
    "display" : "PREFEITURA MUNICIPAL DE PIEDADE DOS GERAIS"
  },
  {
    "code" : "18313007000129",
    "display" : "PREFEITURA MUNICIPAL DE CRUCILANDIA"
  },
  {
    "code" : "17782616000164",
    "display" : "MUNICIPIO DE MATO VERDE"
  },
  {
    "code" : "08753204000105",
    "display" : "PREFEITURA MUNICIPAL DE ALAGOA GRANDE"
  },
  {
    "code" : "14198543000170",
    "display" : "MUNICIPIO DE ITIRUCU"
  },
  {
    "code" : "45093663000136",
    "display" : "MUNICIPIO DE CEDRAL"
  },
  {
    "code" : "53221941000111",
    "display" : "PREFEITURA MUNICIPAL DE FLOREAL"
  },
  {
    "code" : "87613394000131",
    "display" : "MUNICIPIO DE JACUTINGA"
  },
  {
    "code" : "28553121000180",
    "display" : "SERMEDE SERVICO MEDICO E DENTARIO LTDA"
  },
  {
    "code" : "07539984000122",
    "display" : "PREF M ARARIPE"
  },
  {
    "code" : "00274071000182",
    "display" : "CDPI CLINICA DE DIAGNOSTICOS POR IMAGEM LTDA"
  },
  {
    "code" : "75377200000167",
    "display" : "PREFEITURA MUNICIPAL DE CIDADE GAUCHA"
  },
  {
    "code" : "68562826000188",
    "display" : "ASSOC PAIS AMIGOS CRIANCAS PORTADORAS MIELOMENINGOCELE"
  },
  {
    "code" : "01345537000156",
    "display" : "MUNICIPIO DE ALOANDIA"
  },
  {
    "code" : "08033825000114",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE EDEIA"
  },
  {
    "code" : "05150771000189",
    "display" : "CDC CENTRO DE DIAGNOSTICO CREFORM LTDA"
  },
  {
    "code" : "95423000000100",
    "display" : "PREFEITURA MUNICIPAL DE PINHAIS"
  },
  {
    "code" : "18243261000106",
    "display" : "PREFEITURA MUNICIPAL DE SERRANIA"
  },
  {
    "code" : "44431245000149",
    "display" : "PREFEITURA MUNICIPAL DE PIACATU"
  },
  {
    "code" : "09151861000145",
    "display" : "MUNICIPIO DE MALTA"
  },
  {
    "code" : "00840048000108",
    "display" : "UNIMED PIRASSUNUNGA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "11832051000104",
    "display" : "FUNDO MUNICIPAL DE SAUDE DO MUNICIPIO DE AREIA DE BARAUNAS"
  },
  {
    "code" : "01612684000145",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DE PRINCESA"
  },
  {
    "code" : "00699767000150",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DO ALTO JEQUITINHONHA"
  },
  {
    "code" : "18385112000173",
    "display" : "PRFEITURA MUNICIPAL DE SANTA MARGARIDA"
  },
  {
    "code" : "87613147000135",
    "display" : "PREFEITURA MUNICIPAL DE CRISSIUMAL"
  },
  {
    "code" : "01989813000119",
    "display" : "PREFEITURA MUNICIPAL DE LAGUNA CARAPA"
  },
  {
    "code" : "08148470000109",
    "display" : "PREFEITURA MUNICIPAL DE JOAO DIAS"
  },
  {
    "code" : "17947649000117",
    "display" : "PREFEITURA MUNICIPAL DE BARAO DE MONTE ALTO"
  },
  {
    "code" : "18270447000146",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE MANGA"
  },
  {
    "code" : "76966845000106",
    "display" : "PREFEITURA MUNICIPAL DE JOAQUIM TAVORA"
  },
  {
    "code" : "09468040000137",
    "display" : "PREFEITURA MUNICIPAL DE PIRAQUARA"
  },
  {
    "code" : "04215090000199",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CECILIA DO SUL"
  },
  {
    "code" : "87613485000177",
    "display" : "PREFEITURA MUNICIPAL DE VICTOR GRAEFF"
  },
  {
    "code" : "01612502000136",
    "display" : "MUNICIPIO DE CATUTI"
  },
  {
    "code" : "18094839000100",
    "display" : "PREFEITURA MUNICIPAL DE IBERTIOGA"
  },
  {
    "code" : "91900365000128",
    "display" : "SECRETARIA MUNICIPAL DE BARAO DO TRIUNFO"
  },
  {
    "code" : "88203088000190",
    "display" : "PREFEITURA MUNICIPAL DE DAVID CANABARRO"
  },
  {
    "code" : "92402502000167",
    "display" : "PREFEITURA MUNICIPAL DE NOVA ALVORADA"
  },
  {
    "code" : "92412832000133",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO PALMA"
  },
  {
    "code" : "04207638000159",
    "display" : "PREFEITURA MUNICIPAL DE TIO HUGO"
  },
  {
    "code" : "02409761000127",
    "display" : "ASSOCIACAO DE ASSISTENCIA SOCIAL DA IGREJA EVANG ASS DEUS"
  },
  {
    "code" : "00163147000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ARAGUAPAZ"
  },
  {
    "code" : "95780458000117",
    "display" : "PREFEITURA MUNICIPAL DE SANGAO"
  },
  {
    "code" : "01605479000152",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DO BALNEARIO ARROIO DO SILVA"
  },
  {
    "code" : "01612641000160",
    "display" : "MUNICIPIO DE MATINHAS"
  },
  {
    "code" : "87613550000164",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO OURO"
  },
  {
    "code" : "37623501000134",
    "display" : "MUNICIPIO DE JESUPOLIS"
  },
  {
    "code" : "92411933000190",
    "display" : "PREFEITURA MUNICIPAL DE COXILHA"
  },
  {
    "code" : "01612501000191",
    "display" : "PREFEITURA MUNICIPAL DE SERRANOPOLIS DE MINAS"
  },
  {
    "code" : "87613576000102",
    "display" : "PREFEITURA MUNICIPAL DE MACHADINHO"
  },
  {
    "code" : "11107939000176",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SANTA BRIGIDA"
  },
  {
    "code" : "18338285000130",
    "display" : "POSTO DE SAUDE PEDRA NEGRA"
  },
  {
    "code" : "06156160000100",
    "display" : "PREFEITURA MUNICIPAL DE CANTANHEDE"
  },
  {
    "code" : "09241550000177",
    "display" : "CONSULT ODONT BMM FUNARARIA LTDA"
  },
  {
    "code" : "44564821000126",
    "display" : "CONSULT ODONT SINDICATO TRABALHADORES RURAIS SCRPARDO"
  },
  {
    "code" : "07794623000122",
    "display" : "CEMED CARE EMPRESA DE ATENDIMENTO CLICO GERAL LTDA"
  },
  {
    "code" : "01612640000115",
    "display" : "MUNICIPIO DE CATURITE"
  },
  {
    "code" : "46613196000190",
    "display" : "PREFEITURA MUNICIPAL DE SALES"
  },
  {
    "code" : "88546890000182",
    "display" : "PREFEITURA MUNICIPAL DE SANTA ROSA"
  },
  {
    "code" : "44435121000131",
    "display" : "PREFEITURA MUNICIPAL DE BURITAMA"
  },
  {
    "code" : "14108286000138",
    "display" : "MUNICIPIO DE LICINIO DE ALMEIDA"
  },
  {
    "code" : "18025981000197",
    "display" : "PREFEITURA MUNICIPAL DE PIRANGUCU"
  },
  {
    "code" : "01612535000186",
    "display" : "MUNICIPIO DE BARRA DE SANTANA"
  },
  {
    "code" : "91567974000107",
    "display" : "PREFEITURA MUNICIPAL DE NONOAI"
  },
  {
    "code" : "04686242000131",
    "display" : "POLICIA MILITAR DE RORAIMA"
  },
  {
    "code" : "03488834000186",
    "display" : "SESC ADMINISTRACAO REGIONAL NO ESTADO DE RORAIMA"
  },
  {
    "code" : "03786915000162",
    "display" : "SERVICO SOCIAL DA INDUSTRIA"
  },
  {
    "code" : "04219688000156",
    "display" : "FUNDO MUNCIPAL DE SAUDE"
  },
  {
    "code" : "06045971000134",
    "display" : "SERVICO ESPECIALIZADO EM MEDICINA DO TRABALHO"
  },
  {
    "code" : "71559850000172",
    "display" : "INCOR CENTRO DE DIAGNOSTICO AVANCADO LTDA"
  },
  {
    "code" : "92411099000132",
    "display" : "PREFEITURA MUNICIPAL PINHEIRINHO DO VALE"
  },
  {
    "code" : "77003424000134",
    "display" : "MUNICIPIO DE PRUDENTOPOLIS"
  },
  {
    "code" : "82939398000190",
    "display" : "POLO ACADEMIA DA SAUDE DE AGUA DOCE"
  },
  {
    "code" : "41522228000129",
    "display" : "SMS DE SANTA CRUZ DOS MILAGRES"
  },
  {
    "code" : "00136858000188",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE"
  },
  {
    "code" : "13761531000149",
    "display" : "MUNICIPIO DE NOVA VICOSA"
  },
  {
    "code" : "04844012000153",
    "display" : "CLINICA PORTELLA LTDA ME"
  },
  {
    "code" : "92454776000108",
    "display" : "PREFEITURA MUNICIPAL DE IMIGRANTE"
  },
  {
    "code" : "14706049000179",
    "display" : "FUNDACAO HOSPITALAR DE JANAUBA"
  },
  {
    "code" : "06738132000100",
    "display" : "PREFEITURA MUNICIPAL DE CARIRIACU"
  },
  {
    "code" : "76002658000102",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO DO TENENTE"
  },
  {
    "code" : "79373767000116",
    "display" : "MUNICIPIO DE APIUNA"
  },
  {
    "code" : "83102632000193",
    "display" : "PREFEITURA MUNICIPAL DE IMBUIA"
  },
  {
    "code" : "44649812000138",
    "display" : "INTERMEDICA SISTEMA DE SAUDE SA"
  },
  {
    "code" : "45345899000112",
    "display" : "PREFEITURA MUNICIPAL DE MORRO AGUDO"
  },
  {
    "code" : "46754388000117",
    "display" : "PREFEITURA MUNICIPAL DE NUPORANGA"
  },
  {
    "code" : "18666172000164",
    "display" : "PREFEITURA MUNICIPAL DE SAO PEDRO DA UNIAO"
  },
  {
    "code" : "18457267000178",
    "display" : "PREFEITURA MUNICIPAL DE CACHOEIRA DOURADA"
  },
  {
    "code" : "13133909000160",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CARPINA"
  },
  {
    "code" : "17947599000178",
    "display" : "PREFEITURA MUNICIPAL DE VIEIRAS"
  },
  {
    "code" : "82892357000196",
    "display" : "PREFEITURA MUNICIPAL DE RANCHO QUEIMADO"
  },
  {
    "code" : "60194990000178",
    "display" : "INSTITUTO DAS PEQUENAS MISSIONARIAS DE MARIA IMACULADA"
  },
  {
    "code" : "60975174000100",
    "display" : "ASSOCIACAO DE BENEFICENCIA E FILANTROPIA SAO CRISTOVAO"
  },
  {
    "code" : "66234360000166",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE MATA VERDE"
  },
  {
    "code" : "11274201000101",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "82925025000160",
    "display" : "PREFEITURA MUNICIPAL DE NOVA TRENTO"
  },
  {
    "code" : "30110423000125",
    "display" : "LABORATORIO DAFLON LTDA"
  },
  {
    "code" : "01617441000108",
    "display" : "PREFEITURA MUNICIPAL DE CANTAGALO"
  },
  {
    "code" : "17990714000197",
    "display" : "PREFEITURA MUNICIPAL DE CENTRAL DE MINAS"
  },
  {
    "code" : "14105209000124",
    "display" : "MUNICIPIO DE CARINHANHA"
  },
  {
    "code" : "82827148000169",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PINHEIRO PRETO"
  },
  {
    "code" : "76290691000177",
    "display" : "MUNICIPIO DE SANTA CECILIA DO PAVAO"
  },
  {
    "code" : "76290659000191",
    "display" : "MUNICIPIO DE SAO SEBASTIAO DA AMOREIRA"
  },
  {
    "code" : "10113728000183",
    "display" : "PREFEITURA MUNICIPAL BELEM DO SAO FRANCISCO"
  },
  {
    "code" : "65058984000107",
    "display" : "PREFEITURA MUNICIPAL DE ARAPEI"
  },
  {
    "code" : "83009878000115",
    "display" : "MUNICIPIO DE XAVANTINA"
  },
  {
    "code" : "06340100000143",
    "display" : "CENTRO DE FISIOTERAPIA TEUTONIA LTDA"
  },
  {
    "code" : "03507415000225",
    "display" : "SECRETARIA ESTADUAL DE SAUDE DE MATO GROSSO"
  },
  {
    "code" : "75832170000131",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO PARAISO"
  },
  {
    "code" : "75825828000188",
    "display" : "MUNICIPIO DE CONGONHINHAS"
  },
  {
    "code" : "05292594000175",
    "display" : "MUNICIPIO DE LUIS DOMINGUES"
  },
  {
    "code" : "08095960000194",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO SABUGI"
  },
  {
    "code" : "18300996000116",
    "display" : "PREFEITURA MUNICIPAL DE ARAUJOS"
  },
  {
    "code" : "45144748000104",
    "display" : "PREFEITURA MUNICIPAL DE MIRASSOLANDIA"
  },
  {
    "code" : "03354560000132",
    "display" : "PREFEITURA MUNICIPAL DE RIO VERDE"
  },
  {
    "code" : "06342355000145",
    "display" : "ONDOTOLOGIA DO TRABALHO S S LTDA"
  },
  {
    "code" : "46670931000106",
    "display" : "PREFEITURA MUNICIPAL DE QUELUZ"
  },
  {
    "code" : "45660602000103",
    "display" : "PREFEITURA MUNICIPAL DE GASTAO VIDIGAL"
  },
  {
    "code" : "05934685000167",
    "display" : "CLINICA DE NEUROCIRURGIA TARABAL MORALES S S LTDA"
  },
  {
    "code" : "82928664000180",
    "display" : "PREFEITURA MUNICIPAL DE ARMAZEM SMS"
  },
  {
    "code" : "45660628000151",
    "display" : "PREFEITURA MUNICIPAL DE MAGDA"
  },
  {
    "code" : "33719485000127",
    "display" : "CAIXA DE ASSISTENCIA DOS FUNCIONARIO DO BANCO DO BRASIL"
  },
  {
    "code" : "01137116000130",
    "display" : "PREFEITURA MUNICIPAL DE SANTA TEREZINHA DE GOIAS"
  },
  {
    "code" : "18175794000190",
    "display" : "MUNICIPIO DE BANDEIRA DO SUL"
  },
  {
    "code" : "75827204000108",
    "display" : "PREFEITURA MUNICIPAL DE NOVA AMERICA DA COLINA"
  },
  {
    "code" : "02074443000152",
    "display" : "MUNICIPIO DE ITAUEIRA SECRETARIA DE SAUDE"
  },
  {
    "code" : "07597347000102",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DO CARIRI"
  },
  {
    "code" : "11294378000161",
    "display" : "PREFEITURA MUNICIPAL DE PRIMAVERA"
  },
  {
    "code" : "18308726000151",
    "display" : "PREFEITURA MUNICIPAL DE CAMACHO"
  },
  {
    "code" : "11441605000134",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "67662007000140",
    "display" : "PREFEITURA MUNICIPAL DE PRACINHA"
  },
  {
    "code" : "03238961000127",
    "display" : "PREFEITURA MUNICIPAL DE ITAUBA"
  },
  {
    "code" : "01577844000162",
    "display" : "MUNICIPIO DE SAO PEDRO DOS CRENTES"
  },
  {
    "code" : "07954605000160",
    "display" : "MUNICIPIO DE FORTALEZA"
  },
  {
    "code" : "10296887000160",
    "display" : "MUNICIPIO DE VERTENTES"
  },
  {
    "code" : "13348479000101",
    "display" : "MUNICIPIO DE WANDERLEY"
  },
  {
    "code" : "46223715000104",
    "display" : "PREFEITURA MUNICIPAL DE TIMBURI"
  },
  {
    "code" : "10248188000145",
    "display" : "ZOTTICH SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "92000223000177",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE CERRO BRANCO"
  },
  {
    "code" : "94577509000145",
    "display" : "PREFEITURA MUNICIPAL DE GRAMADO XAVIER"
  },
  {
    "code" : "14205959000178",
    "display" : "MUNICIPIO DE LAFAIETE COUTINHO"
  },
  {
    "code" : "44568749000105",
    "display" : "PREFEITURA MUNICIPAL DE QUEIROZ"
  },
  {
    "code" : "78101847000150",
    "display" : "MUNICIPIO DE MISSAL"
  },
  {
    "code" : "01616039000109",
    "display" : "MUNICIPIO DE FREI ROGERIO"
  },
  {
    "code" : "82924390000150",
    "display" : "PREFEITURA MUNICIPAL DE LEOBERTO LEAL"
  },
  {
    "code" : "56024573000100",
    "display" : "SERVICO DE ASSISTENCIA A SAUDE DOS MUNICIPIARIOS DE RIBEIRAO"
  },
  {
    "code" : "87612834000136",
    "display" : "SAMU 192 HORIZONTINA"
  },
  {
    "code" : "92871532000112",
    "display" : "PREFITURA MUNICIPAL DE NOVA PADUA"
  },
  {
    "code" : "87502886000150",
    "display" : "PREFEITURA MUNICIPAL DE PARAI"
  },
  {
    "code" : "01613067000164",
    "display" : "PREFEITURA MUNICIPAL DE TURUCU"
  },
  {
    "code" : "04394880000189",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "16416117000190",
    "display" : "MUNICIPIO DE LAGOA REAL"
  },
  {
    "code" : "08355760000123",
    "display" : "PREFEITURA MUNICIPAL DE ENCANTO"
  },
  {
    "code" : "01612369000118",
    "display" : "PREFEITURA MUNICIPAL DE FERNANDO PEDROZA"
  },
  {
    "code" : "78492576000100",
    "display" : "PREFEITURA MUNICIPAL DE URUPEMA"
  },
  {
    "code" : "04219099000178",
    "display" : "PREFEITURA MUNICIPAL DE PEDRAS ALTAS"
  },
  {
    "code" : "61986402000100",
    "display" : "ASSOCIACAO FILHAS DE SAO CAMILO"
  },
  {
    "code" : "87612982000150",
    "display" : "PREFEITURA MUNICIPAL DE ROQUE GONZALES"
  },
  {
    "code" : "18295329000192",
    "display" : "PREFEITURA MUNICIPAL DE OURO BRANCO"
  },
  {
    "code" : "01611400000104",
    "display" : "PREFEITURA MUNICIPAL DE BOM LUGAR"
  },
  {
    "code" : "31776479000186",
    "display" : "MUNICIPIO DE JOAO NEIVA"
  },
  {
    "code" : "86517638000110",
    "display" : "HOSPITAL SAO JOSE DE URUBICI"
  },
  {
    "code" : "83009928000164",
    "display" : "PREFEITURA MUNICIPAL DE VARGEAO"
  },
  {
    "code" : "44873396000157",
    "display" : "PREFEITURA MUNICIPAL TARABAI"
  },
  {
    "code" : "01580959000106",
    "display" : "PREFEITURA MUNICIPAL DE AMAPA DO MARANHAO"
  },
  {
    "code" : "10417698000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ITAMBE"
  },
  {
    "code" : "11319452000157",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CUMARU"
  },
  {
    "code" : "37226651000104",
    "display" : "PREFEITURA MUNICIPAL DE ALCINOPOLIS"
  },
  {
    "code" : "92034321000125",
    "display" : "FUNDACAO UNIVERSIDADE DE PASSO FUNDO"
  },
  {
    "code" : "04215168000175",
    "display" : "PREFEITURA MUNICIPAL DE PAULO BENTO"
  },
  {
    "code" : "45150166000122",
    "display" : "PREFEITURA MUNICIPAL DE PAULO E FARIA"
  },
  {
    "code" : "04469571000120",
    "display" : "LABORATORIO DE ANALISES VERTENTES LTDA"
  },
  {
    "code" : "27727452000126",
    "display" : "ASSOCIACAO DE BENEFICENCIA E CULTURA DE JOAO NEIVA"
  },
  {
    "code" : "07438468000101",
    "display" : "PREF M DE APUIARES"
  },
  {
    "code" : "18316257000112",
    "display" : "PREFEITURA MUNICIPAL DE PIEDADE DE PONTE NOVA"
  },
  {
    "code" : "17947623000179",
    "display" : "PREFITURA MUNICIPAL DE MIRADOURO"
  },
  {
    "code" : "01613233000122",
    "display" : "PREFEITURA MUNICIPAL DE IMBE DE MINAS"
  },
  {
    "code" : "07661192000126",
    "display" : "PREF M MARTINOPOLE"
  },
  {
    "code" : "01767722000139",
    "display" : "PREFEITURA MUNICIPAL DE MONTES CLAROS DE GOIAS"
  },
  {
    "code" : "76238435000130",
    "display" : "PM DE SAO JOAO DO CAIUA"
  },
  {
    "code" : "28812576000172",
    "display" : "CENTRO POPULAR PROMELHORAMENTOS DE BOM JESUS"
  },
  {
    "code" : "91566851000151",
    "display" : "PREFEITURA MUNICIPAL DE SAO JORGE"
  },
  {
    "code" : "01164292000160",
    "display" : "MUNICIPIO DE CACU"
  },
  {
    "code" : "87851200000136",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS"
  },
  {
    "code" : "75845503000167",
    "display" : "PREFEITURA MUNICIPAL DE CENTENARIO DO SUL"
  },
  {
    "code" : "92017516000167",
    "display" : "CONGREGACAO DE NOSSA SENHORA"
  },
  {
    "code" : "12364881000109",
    "display" : "PREFEITURA MUNICIPAL DE SAO MIGUEL DOS MILAGRES"
  },
  {
    "code" : "18677633000102",
    "display" : "PREFEITURA MUNICIPAL CORREGO DO BOM JESUS"
  },
  {
    "code" : "18025924000108",
    "display" : "PREFEITURA MUNICIPAL DELFIM MOREIRA"
  },
  {
    "code" : "18241760000156",
    "display" : "PREFEITURA MUNICIPAL DE FORTALEZA DE MINAS"
  },
  {
    "code" : "32972424000104",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO POVO"
  },
  {
    "code" : "01619104000141",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE QUARTO CENTENARIO"
  },
  {
    "code" : "18771238000186",
    "display" : "PREFEITURA MUNICIPAL DE MATOZINHOS"
  },
  {
    "code" : "00006874000156",
    "display" : "PREFEITURA MUNICIPAL DE NOVO BRASIL"
  },
  {
    "code" : "01740430000102",
    "display" : "PREFEITURA MUNICIPAL DE CABECEIRAS DE GOIAS"
  },
  {
    "code" : "01763614000198",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO ALEGRE DE GOIAS"
  },
  {
    "code" : "02355675000189",
    "display" : "MUNICIPIO DE BARRO ALTO"
  },
  {
    "code" : "01067990000148",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANTA RITA DO ARAGUAIA"
  },
  {
    "code" : "83506030000100",
    "display" : "BENEFICENCIA CAMILIANA DO SUL"
  },
  {
    "code" : "13104112000134",
    "display" : "PREFEITURA MUNICIPAL DE MOITA BONITA"
  },
  {
    "code" : "13113287000108",
    "display" : "PREFEITURA MUNICIPAL DE MONTE ALEGRE DE SERGIPESE"
  },
  {
    "code" : "13094222000162",
    "display" : "PREFEITURA MUNICIPAL DE MURIBECA"
  },
  {
    "code" : "13101308000175",
    "display" : "PREFEITURA MUNICIPAL DE NOSSA SENHORA APARECIDA"
  },
  {
    "code" : "13113766000124",
    "display" : "PREFEITURA MUNICIPAL DE NOSSA SENHORA DE LOURDES"
  },
  {
    "code" : "13100482000101",
    "display" : "MUNICIPIO DE PEDRA MOLE"
  },
  {
    "code" : "13098736000196",
    "display" : "PREFEITURA MUNICIPAL DE PEDRINHAS"
  },
  {
    "code" : "13114004000142",
    "display" : "PREFEITURA MUNICIPAL DE POCO REDONDO"
  },
  {
    "code" : "13075676000196",
    "display" : "LABORATORIO CLINICO SERGIPANO LTDA"
  },
  {
    "code" : "58837188000107",
    "display" : "UNIMED SALTO ITU COOPERATIVA MEDICA"
  },
  {
    "code" : "17695016000169",
    "display" : "PREFEITURA MUNICIPAL DE CORINTO"
  },
  {
    "code" : "01613619000134",
    "display" : "PREFEITURA MUNICIPAL DE TUPIRAMA"
  },
  {
    "code" : "95589271000130",
    "display" : "PREFEITURA MUNICIPAL DE FLOR DA SERRA DO SUL"
  },
  {
    "code" : "31796659000120",
    "display" : "PREFEITURA MUNICIPAL DE ALTO RIO NOVO"
  },
  {
    "code" : "08160756000100",
    "display" : "PRFEITURA MUNICIPAL DE SITIO NOVO"
  },
  {
    "code" : "08159089000145",
    "display" : "PREFEITURA MUNICIPAL DE TANGARA"
  },
  {
    "code" : "80637457000140",
    "display" : "PREFEITURA MUNICIPAL DE JARDINOPOLIS"
  },
  {
    "code" : "11234776000192",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE TUCUMA"
  },
  {
    "code" : "09072448000195",
    "display" : "PREFEITURA MUNICIPAL DE NATUBA"
  },
  {
    "code" : "02162856000199",
    "display" : "SINDICATO DOS TRABALHADORES METALURGICOS DE LEOPOLDINA"
  },
  {
    "code" : "17734906000132",
    "display" : "PREFEITURA MUNICIPAL DE PALMA"
  },
  {
    "code" : "00079806000117",
    "display" : "PREFEITURA MUNICIPAL DE CACHOEIRA DOURADA"
  },
  {
    "code" : "11418606000168",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SAO JOSE DE ESPINHARAS"
  },
  {
    "code" : "01612643000159",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CECILIA"
  },
  {
    "code" : "09074998000143",
    "display" : "PREFEITURA MUNICIPAL DE SAO SEBASTIAO DO UMBUZEIRO"
  },
  {
    "code" : "08916124000123",
    "display" : "MUNICIPIO DE SAO VICENTE DO SERIDO"
  },
  {
    "code" : "11944899000117",
    "display" : "INSTITUTO DE RECURSOS HUMANOS IRH"
  },
  {
    "code" : "45196698000109",
    "display" : "PREFEITURA MUNICIPAL DA ESTANCIA TURISTICA DE BANANAL"
  },
  {
    "code" : "10557425000150",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PITIMBU"
  },
  {
    "code" : "08787236000202",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SOLANEA"
  },
  {
    "code" : "05829577000124",
    "display" : "PREFEITURA MUNICIPAL DE SAO PAULO DE OLIVENCA"
  },
  {
    "code" : "04877056000180",
    "display" : "SINDICATO DOS TRABALHADORES RURAIS DE CASTANHAL"
  },
  {
    "code" : "12461646000155",
    "display" : "PREFEITURA MUNICIPAL DE IBICUITINGA"
  },
  {
    "code" : "02155331000126",
    "display" : "PREFEITURA MUNICIPAL DE PINDORAMA"
  },
  {
    "code" : "05465560000135",
    "display" : "MOB LABORATORIO DE ANALISES CLINICAS S S CENTRO"
  },
  {
    "code" : "10570295000195",
    "display" : "PREFEITURA MUNICIPAL DE BOA VENTURA"
  },
  {
    "code" : "12257765000190",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "86445293000136",
    "display" : "UNIVERSIDADE DO SUL DE SANTA CATARINA UNISUL"
  },
  {
    "code" : "12207411000131",
    "display" : "PREFEITURA MUNICIPAL DE OLHO DAGUA GRANDE"
  },
  {
    "code" : "93539138000144",
    "display" : "PREFEITURA MUNICIPAL DE CENTENARIO"
  },
  {
    "code" : "94187341000161",
    "display" : "PREFEITURA MUNICIPAL DE NOVO MACHADO"
  },
  {
    "code" : "04215918000109",
    "display" : "MUNICIPIO DE LAGOA BONITA DO SUL"
  },
  {
    "code" : "05268526000170",
    "display" : "INSTITUTO DE SAUDE E GESTAO HOSPITALAR ISGH"
  },
  {
    "code" : "24855058000185",
    "display" : "PREFEITURA MUNICIPAL DE SIMOLANDIA"
  },
  {
    "code" : "01599748000115",
    "display" : "COOPERSAUDE COOPERATIVA DE SAUDE E SERVICOS CORRELATOS"
  },
  {
    "code" : "17947607000186",
    "display" : "PREFEITURA MUNICIPAL DE PATROCINIO DO MURIAE"
  },
  {
    "code" : "03289068000120",
    "display" : "AMP SERVICOS DE DIAGNOSTICOS POR IMAGEM LTDA"
  },
  {
    "code" : "77398154000108",
    "display" : "PREFEITURA MUNICIPAL DE JESUITAS"
  },
  {
    "code" : "25064098000171",
    "display" : "PREFEITURA MUNICIPAL DE ANGICO"
  },
  {
    "code" : "60214517000105",
    "display" : "UNIMED DE SAO JOSE DOS CAMPOS COOPERATIVO DE TRABALHO MEDICO"
  },
  {
    "code" : "75457341000190",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE JAGUAPITA"
  },
  {
    "code" : "04378330001300",
    "display" : "SECRETARIA DA SEGURANCA PUBLICA CORPO DE BOMBEIROS DO ESTADO"
  },
  {
    "code" : "87613527000170",
    "display" : "PREFEITURA MUNICIPAL DE COLORADO"
  },
  {
    "code" : "11521101000124",
    "display" : "CENTRO DE ENDOSCOPIA DIGESTIVA DO RECIFE"
  },
  {
    "code" : "01173053000177",
    "display" : "MUNICIPIO DE AGUA LIMPA"
  },
  {
    "code" : "02683497000115",
    "display" : "SMS SAO GONCALO DO GURGUEIA"
  },
  {
    "code" : "14147904000159",
    "display" : "MUNICIPIO DE FLORESTA AZUL"
  },
  {
    "code" : "18677617000101",
    "display" : "PREFEITURA MUNICIPAL DE TOLEDO"
  },
  {
    "code" : "04033205000124",
    "display" : "FUNDO DE SAUDE DA POLICIA MILITAR DO ESTADO DO ACRE FUNSAU"
  },
  {
    "code" : "75666131000101",
    "display" : "FUNDO MUNICIPAL DE SAUDE BARRACAO"
  },
  {
    "code" : "09477318000132",
    "display" : "PREFEITURA MUNICIPAL DA LAPA"
  },
  {
    "code" : "75443812000100",
    "display" : "MUNICIPIO DE GUAPIRAMA"
  },
  {
    "code" : "37275849000188",
    "display" : "PREFEITURA MUNICIPAL DE CASTELANDIA"
  },
  {
    "code" : "01612380000188",
    "display" : "UNIDADE DE SAUDE DA FAMILIA DE VENHA VER"
  },
  {
    "code" : "46634176000104",
    "display" : "PREFEITURA MUNICIPAL DE ARANDU"
  },
  {
    "code" : "08730943000181",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CAPIM"
  },
  {
    "code" : "75475038000110",
    "display" : "PM DE AMAPORA"
  },
  {
    "code" : "37465598000102",
    "display" : "PREFEITURA MUNICIPAL DE NOVA GUARITA"
  },
  {
    "code" : "01067206000100",
    "display" : "MUNICIPIO DE DIVINOPOLIS DE GOIAS"
  },
  {
    "code" : "24517476000162",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ENCANTO"
  },
  {
    "code" : "08355489000126",
    "display" : "MUNICIPIO DE DOUTOR SEVERIANO"
  },
  {
    "code" : "08357634000108",
    "display" : "MUNICIPIO DE RIACHO DE SANTANA"
  },
  {
    "code" : "11494230000170",
    "display" : "PREFEITURA MUNICIPAL BONITO DE SANTA FE"
  },
  {
    "code" : "10435066000168",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE UIRAUNA"
  },
  {
    "code" : "13827027000102",
    "display" : "MUNICIPIO DE SAO FELIPE"
  },
  {
    "code" : "03038683000164",
    "display" : "SMS DE SANTO ANTONIO DOS MILAGRES"
  },
  {
    "code" : "08148454000116",
    "display" : "PREFEITURA MUNICIPAL DO PARANA"
  },
  {
    "code" : "18114215000107",
    "display" : "PREFEITURA MUNICIPAL DE PEDRA DOURADA"
  },
  {
    "code" : "06554844000160",
    "display" : "ELESBAO VELOSO PREFEITURA"
  },
  {
    "code" : "08084014000142",
    "display" : "SECRETARIA DE SAUDE CAMPO GRANDE"
  },
  {
    "code" : "14042667000161",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ESTEVAO"
  },
  {
    "code" : "10131076000100",
    "display" : "MUNICIPIO DE BREJAO"
  },
  {
    "code" : "05059936000101",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO TAUA"
  },
  {
    "code" : "03762569000182",
    "display" : "CENTRO MEDICO DE DIAGNOSTICO LABORATORIAL LTDA"
  },
  {
    "code" : "46810099000198",
    "display" : "MELLO LABORATORIO MEDICO DE ANALISES LTDA"
  },
  {
    "code" : "03191148000149",
    "display" : "LABORATORIO VILA RICA S C"
  },
  {
    "code" : "73471989000195",
    "display" : "SEST SERVICOS SOCIAL DE TRANSPORTE"
  },
  {
    "code" : "05565310000177",
    "display" : "CENTRO INTEGRADO DA SAUDE LTDA"
  },
  {
    "code" : "76282706000155",
    "display" : "PREFEITURA MUNICIPAL DE FLORESTA"
  },
  {
    "code" : "01740588000182",
    "display" : "PREFEITURA MUNICIPAL DE GUARANI DE GOIAS"
  },
  {
    "code" : "10693418000185",
    "display" : "HOMARCO ANALISES CLINICAS E SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "01612334000189",
    "display" : "PREFEITURA MUNICIPAL DE JUNCO DO MARANHAO"
  },
  {
    "code" : "87612859000130",
    "display" : "MUNICIPIO DE CAMPINA DAS MISSOES"
  },
  {
    "code" : "44649812001614",
    "display" : "INTERMEDICA SISTEMA DE SAUDE S A"
  },
  {
    "code" : "08154015000116",
    "display" : "PREFEITURA MUNICIPAL DE SAO FRANCISCO DO OESTE"
  },
  {
    "code" : "08148553000106",
    "display" : "PREFEITURA MUNICIPAL DE ITAU"
  },
  {
    "code" : "44431161000105",
    "display" : "PREFEITURA MUNICIPAL DE GABRIEL MONTEIRO"
  },
  {
    "code" : "01612376000110",
    "display" : "PREFEITURA MUNICIPAL DE TRIUNFO POTIGUAR"
  },
  {
    "code" : "70031570000124",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE AGUA NOVA"
  },
  {
    "code" : "08159162000189",
    "display" : "CENTRAL DE REGULACAO LAGOA DE VELHOS"
  },
  {
    "code" : "33809609000165",
    "display" : "SOCIEDADE UNIVERSITARIA GAMA FILHO"
  },
  {
    "code" : "01608768000105",
    "display" : "PREFEITURA MUNICIPAL DE NOVA COLINAS"
  },
  {
    "code" : "01612471000113",
    "display" : "PREFEITURA MUNICIPAL DE ALGODAO DE JANDAIRA"
  },
  {
    "code" : "23515703000158",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "10572500000151",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE CAPELA DE SANTANA"
  },
  {
    "code" : "18132712000120",
    "display" : "PREFEITURA MUNICIPAL DE CANAA"
  },
  {
    "code" : "04056230000123",
    "display" : "MUNICIPIO DE SAO LUIZ"
  },
  {
    "code" : "11293682000194",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01640339000115",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "44857027000170",
    "display" : "PREFEITURA MUNICIPAL DE NARANDIBA"
  },
  {
    "code" : "41522293000154",
    "display" : "PM DE CALDEIRAO GRANDE DO PIAUI"
  },
  {
    "code" : "82939455000131",
    "display" : "MUNICIPIO DE IRANI"
  },
  {
    "code" : "11487835000134",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE RUSSAS CPSMR"
  },
  {
    "code" : "13071253000106",
    "display" : "MUNICIPIO DE PRESIDENTE TANCREDO NEVES"
  },
  {
    "code" : "28964252000150",
    "display" : "FUNDACAO BENEDITO PEREIRA NUNES"
  },
  {
    "code" : "05257517000184",
    "display" : "CLINICA MEDICA DR NEI LTDA"
  },
  {
    "code" : "93845519000151",
    "display" : "ACADEMIA DE SAUDE"
  },
  {
    "code" : "10263825000152",
    "display" : "PERICIA FORENSE DO ESTADO DO CEARA"
  },
  {
    "code" : "67360396000159",
    "display" : "PREFEITURA MUNICIPAL DE BARRA DO CHAPEU"
  },
  {
    "code" : "08096612000131",
    "display" : "PREFEITURA MUNICIPAL DE SAO FERNANDO"
  },
  {
    "code" : "01174580000104",
    "display" : "MUNICIPIO DE MARZAGAO"
  },
  {
    "code" : "11650248000114",
    "display" : "FUNDO MUNICIPAL DE SAUDE DO MUNICIPIO DE ADUSTINA"
  },
  {
    "code" : "13922529000104",
    "display" : "INSTITUTO DE MEDICINA DIAGNOSTICO DO SUL DO PARA LTDA ME"
  },
  {
    "code" : "13758313000155",
    "display" : "MUNICIPIO DE NILO PECANHA"
  },
  {
    "code" : "76995422000106",
    "display" : "MUNICIPIO DE SAO JOAO"
  },
  {
    "code" : "03155942000137",
    "display" : "PREFEITURA MUNICIPAL DE GLORIA DE DOURADOS"
  },
  {
    "code" : "07757894000108",
    "display" : "PRONTO ATENDIMENTO DA CLINICA SANTA MARIA LTDA ME"
  },
  {
    "code" : "16513178000176",
    "display" : "UNIMED BELO HORIZONTE COOPERATIVA DE TRABALHO MEDICO LTDA"
  },
  {
    "code" : "00394429005099",
    "display" : "COMANDO DA AERONAUTICA"
  },
  {
    "code" : "17783226000109",
    "display" : "PREFEITURA MUNICIPAL DE JUIZ DE FORA"
  },
  {
    "code" : "13894894000152",
    "display" : "MUNICIPIO DE BOA NOVA"
  },
  {
    "code" : "27167444000253",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANTA TERESA"
  },
  {
    "code" : "01254452000162",
    "display" : "CONSORCIO CONSTRUTOR CMT"
  },
  {
    "code" : "02395812000109",
    "display" : "PREFEITURA MUNICIPAL DE FORMOSO"
  },
  {
    "code" : "01489511000181",
    "display" : "CLINICA DR FRANCISCO DE BIASE LTDA"
  },
  {
    "code" : "67662452000100",
    "display" : "PREFEITURA MUNICIPAL DE ROSANA"
  },
  {
    "code" : "18243295000192",
    "display" : "MUNICIPIO DE CONCEICAO DA APARECIDA"
  },
  {
    "code" : "63451363000163",
    "display" : "PREFEITURA MUNICIPAL DE TURIACU"
  },
  {
    "code" : "09537092000118",
    "display" : "CORPO DE BOMBEIROS MILITAR DA PARAIBA"
  },
  {
    "code" : "18188235000114",
    "display" : "PREFEITURA MUNICIPAL DE SOLEDADE DE MINAS"
  },
  {
    "code" : "01611536000106",
    "display" : "PREFEITURA MUNICIPAL SENADOR SALGADO FILHO"
  },
  {
    "code" : "93317980000131",
    "display" : "PREFEITURA MUNICIPAL"
  },
  {
    "code" : "07523565000100",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SEROPEDICA"
  },
  {
    "code" : "12097798000110",
    "display" : "FUNDO MUNICIPAL DE SAUDE FMS"
  },
  {
    "code" : "51842177000176",
    "display" : "PREFEITURA MUNICIPAL DE POPULINA"
  },
  {
    "code" : "12023070000144",
    "display" : "SMS ENGENHEIRO PAULO DE FRONTIN"
  },
  {
    "code" : "04311955000110",
    "display" : "SMSQV FUNDO MUNICIPAL DE SAUDE DE MARICA"
  },
  {
    "code" : "42498725000363",
    "display" : "RIO DE JANEIRO SECRETARIA DE EST DE SEGURANCA PUBLICA"
  },
  {
    "code" : "55354302000150",
    "display" : "PREFEITURA MUNICIPAL DE TACIBA"
  },
  {
    "code" : "45547395000185",
    "display" : "PREFEITURA MUNICIPAL DE IACRI"
  },
  {
    "code" : "44919611000103",
    "display" : "PREFEITURA MUNICIPAL DE INUBIA PAULISTA"
  },
  {
    "code" : "44482248000101",
    "display" : "CENTRO DE SAUDE DE OCAUCU"
  },
  {
    "code" : "46634184000142",
    "display" : "PREFEITURA MUNICIPAL DE CERQUEIRA CESAR"
  },
  {
    "code" : "46634515000144",
    "display" : "PREFEITURA MUNICIPAL DE AREIOPOLIS"
  },
  {
    "code" : "10444584000148",
    "display" : "FUNDO MUNICIPAL DE SAUDE DA BARRA"
  },
  {
    "code" : "27167402000131",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO CALCADO"
  },
  {
    "code" : "75458836000133",
    "display" : "PM DE ITAUNA DO SUL"
  },
  {
    "code" : "05149158000141",
    "display" : "PREFEITURA MUNICIPAL DE PEIXE BOI"
  },
  {
    "code" : "18025908000115",
    "display" : "PREFEITURA MUNICIPAL DE CONCEICAO DAS PEDRAS"
  },
  {
    "code" : "18348722000105",
    "display" : "PREFEITURA MUNICIPAL DE CORONEL MURTA"
  },
  {
    "code" : "76205665000101",
    "display" : "PREFEITURA MUNICIPAL DE MARMELEIRO"
  },
  {
    "code" : "46522975000180",
    "display" : "PREFEITURA MUNICIPAL DE RIO GRANDE DA SERRA"
  },
  {
    "code" : "01612585000163",
    "display" : "SMS DE JUREMA"
  },
  {
    "code" : "02802085000157",
    "display" : "SMS DE SAO FRANCISCO DE ASSIS DO PIAUI"
  },
  {
    "code" : "17747940000141",
    "display" : "REDE FARMACIA DE MINAS"
  },
  {
    "code" : "18243287000146",
    "display" : "PREFEITURA MUNICIPAL DE CARMO DO RIO CLARO"
  },
  {
    "code" : "03773834000128",
    "display" : "SERVICO SOCIAL DA INDUSTRIA DEP REG DE MG SESI MG"
  },
  {
    "code" : "45374469000129",
    "display" : "PREFEITURA MUNICIPAL DE SANTA ERNESTINA"
  },
  {
    "code" : "12352501000116",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE RUROPOLIS"
  },
  {
    "code" : "02686565000108",
    "display" : "CLINICAS E DIAGNOSTICOS LITORAL SUL LTDA"
  },
  {
    "code" : "01351667000100",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "06021323000148",
    "display" : "PREFEITURA MUNICIPAL DE ALTAMIRA DO MARANHAO"
  },
  {
    "code" : "53300331000103",
    "display" : "PREFEITURA MUNICIPAL DE PARAPUA"
  },
  {
    "code" : "46477618000148",
    "display" : "PREFEITURA MUNICIPAL DE SALMOURAO"
  },
  {
    "code" : "54409461002438",
    "display" : "INSTITUTO EDUCACIONAL PIRACICABANO"
  },
  {
    "code" : "46599817000129",
    "display" : "PREFEITURA MUNICIPAL DE ALVARES FLORENCE"
  },
  {
    "code" : "06553721000105",
    "display" : "PM DE FRONTEIRAS"
  },
  {
    "code" : "01668772000169",
    "display" : "SMS DE GEMINIANO"
  },
  {
    "code" : "05989116000119",
    "display" : "POSTO DE SAUDE DO CALAFATE"
  },
  {
    "code" : "17857442000151",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA DE CALDAS"
  },
  {
    "code" : "91558650000102",
    "display" : "PREFEITURA MUNICIPAL DE MORRO REDONDO"
  },
  {
    "code" : "51814960000126",
    "display" : "PREFEITURA MUNICIPAL DE DOURADO"
  },
  {
    "code" : "45282704000132",
    "display" : "PREFEITURA MUNICIPAL DE SANTA LUCIA"
  },
  {
    "code" : "04208358000165",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO SUL"
  },
  {
    "code" : "91566885000146",
    "display" : "PREFEITURA MUNICIPAL DE PROTASIO ALVES"
  },
  {
    "code" : "92401553000174",
    "display" : "PREFEITURA MUNICIPAL DE RIOZINHO"
  },
  {
    "code" : "91987719000113",
    "display" : "PREFEITURA MUNICIPAL DE SANTA TEREZA"
  },
  {
    "code" : "02655907000114",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DA NOVA ALTA PAULISTA"
  },
  {
    "code" : "83102749000177",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO ALEGRE"
  },
  {
    "code" : "45142684000102",
    "display" : "PREFEITURA MUNICIPAL DE JACI"
  },
  {
    "code" : "07682651000158",
    "display" : "PREF M PENTECOSTE"
  },
  {
    "code" : "27165182000107",
    "display" : "PREFEITURA MUNICIPAL DE FUNDAO"
  },
  {
    "code" : "76920818000194",
    "display" : "MUNICIPIO DE SAO JOSE DA BOA VISTA"
  },
  {
    "code" : "34005884000199",
    "display" : "CLINICA DE OBSTETRICIA E GINECOLOGIA DR GERALDO FISCHER LTDA"
  },
  {
    "code" : "13344320000100",
    "display" : "ASSOCIACAO BENEFIFIENTE SAO FRANCISCO DE ASSIS"
  },
  {
    "code" : "05837521000111",
    "display" : "CENTRO DE HEMOTERAPIA E HEMATOLOGIA DO PARA"
  },
  {
    "code" : "01612756000154",
    "display" : "PREFEITURA MUNICIPAL DE SANTA RITA DO NOVO DESTINO"
  },
  {
    "code" : "13721188000109",
    "display" : "MUNICIPIO DE BUERAREMA"
  },
  {
    "code" : "91681361000104",
    "display" : "ASSOCIACAO CONGREGACAO DE SANTA CATARINA"
  },
  {
    "code" : "80636475000108",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CHAPECO"
  },
  {
    "code" : "33000167023667",
    "display" : "PETROLEO BRASILEIRO SA"
  },
  {
    "code" : "44543999000190",
    "display" : "PREFEITURA MUNICIPAL DE PLATINA"
  },
  {
    "code" : "03503620000131",
    "display" : "PREFEITURA MUNICIPAL DE LUCIARA"
  },
  {
    "code" : "44430783000119",
    "display" : "PREFEITURA MUNICIPAL DE BILAC"
  },
  {
    "code" : "52381720000148",
    "display" : "PREFEITURA MUNICIPAL DE COLOMBIA"
  },
  {
    "code" : "87612925000171",
    "display" : "PREFEITURA MUNICIPAL DE CAICARA"
  },
  {
    "code" : "18307470000168",
    "display" : "PREFEITURA MUNICIPAL SAO GERALDO DA PIEDADE"
  },
  {
    "code" : "01610568000197",
    "display" : "PREFEITURA MUNICIPAL DE MACAMBARA"
  },
  {
    "code" : "16901381000110",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DOS PATOS"
  },
  {
    "code" : "03777433000146",
    "display" : "SERVICO SOCIAL DA INDUSTRIA SESI DEPARTAMENTO REGIONAL DO TO"
  },
  {
    "code" : "46364220000103",
    "display" : "PREFEITURA MUNICIPAL DE TORRINHA"
  },
  {
    "code" : "17894056000130",
    "display" : "PREFEITURA MUNICIPAL DE CLARAVAL"
  },
  {
    "code" : "83395921000390",
    "display" : "FUNDACAO UNIVERSIDADE DO CONTESTADO CAMPUS DE CONCORDIA"
  },
  {
    "code" : "95782793000154",
    "display" : "UNIDADE DE SAUDE BELLATORRES"
  },
  {
    "code" : "13546668000180",
    "display" : "LEME LABORATORIO DE END E METABOLOGIA DA BAHIA S S LTDA"
  },
  {
    "code" : "82951294000100",
    "display" : "FUNDO PENITENCIARIO DO ESTADO DE SANTA CATARINA"
  },
  {
    "code" : "94187358000119",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SAO JOSE DO INHACORA RS"
  },
  {
    "code" : "18094870000132",
    "display" : "PREFEITURA MUNICIPAL DE SENHORA DOS REMEDIOS"
  },
  {
    "code" : "45100138000109",
    "display" : "UNIMED SAO JOSE DO RIO PRETO COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "45724952000196",
    "display" : "PREFEITURA MUNICIPAL DE TURIUBA"
  },
  {
    "code" : "91984492000152",
    "display" : "PREFEITURA MUNICIPAL DE SAO VENDELINO"
  },
  {
    "code" : "00038174000143",
    "display" : "FUNDACAO UNIVERSIDADE DE BRASILIA"
  },
  {
    "code" : "13071204000165",
    "display" : "MUNICIPIO DE IGRAPIUNA"
  },
  {
    "code" : "82915232000134",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE TIMBE DO SUL"
  },
  {
    "code" : "01614158000114",
    "display" : "PREFEITURA MUNICIPAL DE CARAA"
  },
  {
    "code" : "08110884000149",
    "display" : "PREFEITURA MUNICIPAL DE BENTO FERNANDES"
  },
  {
    "code" : "18128280000183",
    "display" : "PREFEITURA MUNICIPAL DE DIVINESIA"
  },
  {
    "code" : "46068425000133",
    "display" : "UNIVERSIDADE ESTADUAL DE CAMPINAS"
  },
  {
    "code" : "60922168000186",
    "display" : "ASSOCIACAO CONGREGACAO DE SANTA CATARINA"
  },
  {
    "code" : "19559012000189",
    "display" : "FUNDACAO JOSE BONIFACIO LAFAIETTE DE ANDRADA"
  },
  {
    "code" : "00027722000130",
    "display" : "PREFEITURA MUNICIPAL DE SANTA ISABEL"
  },
  {
    "code" : "87613378000149",
    "display" : "PREFEITURA MUNICIPAL DE SAO VALENTIM"
  },
  {
    "code" : "94442241000134",
    "display" : "PREFEITURA MUNICIPAL DE SAO VALERIO DO SUL"
  },
  {
    "code" : "01615515000169",
    "display" : "PREFEITURA MUNICIPAL DE TABAI"
  },
  {
    "code" : "60448040000122",
    "display" : "CENTRO DE SAUDE ESCOLA PROF SAMUEL B PESSOA"
  },
  {
    "code" : "02411726000142",
    "display" : "PREFEITURA MUNICIPAL DE ITACAJA TO"
  },
  {
    "code" : "92451152000129",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "66652926000170",
    "display" : "PERFIL SERVICOS MEDICOS SS LTDA"
  },
  {
    "code" : "02195583000189",
    "display" : "ASSOCIACAO DE APOIO A TERCEIRA IDADE"
  },
  {
    "code" : "28683712000171",
    "display" : "SANTA CASA DE MISERICODIA DE BARRA MANSA"
  },
  {
    "code" : "01800242000122",
    "display" : "PREFEITURA MUNICIPAL DE ALVORADA"
  },
  {
    "code" : "07370004000100",
    "display" : "CLINICA SANTO ESPIRITO LTDA"
  },
  {
    "code" : "34154443000159",
    "display" : "CLINICA RIO S C LTDA"
  },
  {
    "code" : "18017426000113",
    "display" : "PREFEITURA MUNICIPAL DE CAPITAO ENEAS"
  },
  {
    "code" : "64037872000107",
    "display" : "PREFEITURA MUNICIPAL DE ILHA COMPRIDA"
  },
  {
    "code" : "01612817000183",
    "display" : "PREFEITURA MUNICIPAL DE VILA PROPICIO"
  },
  {
    "code" : "02884153000174",
    "display" : "PREFEITURA MUNICIPAL DE BREJINHO DE NAZARE"
  },
  {
    "code" : "08096596000187",
    "display" : "PREFEITURA MUNICIPAL DE TIMBAUBA DOS BATISTAS"
  },
  {
    "code" : "10847115000170",
    "display" : "GEST SAUDE GESTAO E SERVICOS DE SAUDE LTDA EPP"
  },
  {
    "code" : "37426509000100",
    "display" : "PREFEITURA MUNICIPAL DE JUARINA"
  },
  {
    "code" : "76247329000113",
    "display" : "PREFEITURA MUNICIPAL DE TUNEIRAS DO OESTE"
  },
  {
    "code" : "01613323000113",
    "display" : "MUNICIPIO DE SAO FRANCISCO"
  },
  {
    "code" : "18667477000190",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE CASA GRANDE"
  },
  {
    "code" : "92453836000160",
    "display" : "PREFEITURA MUNICIPAL DE IPIRANGA DO SUL"
  },
  {
    "code" : "02889449000188",
    "display" : "SMS DE HUGO NAPOLEAO"
  },
  {
    "code" : "87613360000147",
    "display" : "PREFEITURA MUNICIPAL DE SEVERIANO DE ALMEIDA"
  },
  {
    "code" : "16417792000134",
    "display" : "MUNICIPIO DE SITIO DO MATO"
  },
  {
    "code" : "38070413000115",
    "display" : "CLIVAC CLINICA DE VACINAS E PEDIATRIA P PRINCIPE SC LTDA"
  },
  {
    "code" : "02845135000183",
    "display" : "DIAGMED MOVEL SISTEMAS OPERACIONAIS MOVEIS LTDA"
  },
  {
    "code" : "15254949000195",
    "display" : "ASSOCIACAO CULTURAL E EDUCACIONAL DO PARA"
  },
  {
    "code" : "01177318000105",
    "display" : "HOSPITAL DE OLHOS FRANCISCO VILAR"
  },
  {
    "code" : "85461093000104",
    "display" : "ASSOCIACAO HOSPITALAR E EDUCACIONAL DE POMERODE"
  },
  {
    "code" : "87612818000143",
    "display" : "PREFEITURA MUNICIPAL DE SANTO CRISTO"
  },
  {
    "code" : "13183513000127",
    "display" : "FUNDACAO DE SAUDE SAPUCAIA DO SUL"
  },
  {
    "code" : "10243406000159",
    "display" : "FUNDO MUNICIPAL DE SAUDE FARIAS BRITO"
  },
  {
    "code" : "21256425000136",
    "display" : "FUNDACAO UNIVERSIDADE DE ITAUNA"
  },
  {
    "code" : "29435005000129",
    "display" : "ESHO EMPRESA DE SERVICOS HOSPITALARES SA"
  },
  {
    "code" : "33070228000107",
    "display" : "CLINICA RADIOLOGICA LUIZ FELIPPE MATTOSO LTDA"
  },
  {
    "code" : "45339611000105",
    "display" : "MUNICIPIO DE TAIUVA"
  },
  {
    "code" : "12251468000138",
    "display" : "PREFEITURA MUNICIPAL DE OLHO DAGUA DAS FLORES"
  },
  {
    "code" : "82929407000162",
    "display" : "PREFEITURA MUNICIPAL DE SIDEROPOLIS"
  },
  {
    "code" : "90484320000157",
    "display" : "PREFEITURA MUNICIPAL DE TUPANCI DO SUL"
  },
  {
    "code" : "87613634000106",
    "display" : "PREFEITURA MUNICIPAL DE TUPARENDI"
  },
  {
    "code" : "01611538000103",
    "display" : "PREFEITURA MUNICIPAL DE UBIRETAMA"
  },
  {
    "code" : "04553780000158",
    "display" : "CONSULTORIO MEDICO SIND IGARAPEACU"
  },
  {
    "code" : "05126032000151",
    "display" : "SINDICATO DOS TRABALHADORES DE SAO FRANCISCO DO PARA"
  },
  {
    "code" : "01095667000188",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DA MICROREGIAO DO VALE DO"
  },
  {
    "code" : "51315067000156",
    "display" : "SOMA PATOLOGIA CLINICA S C LTDA"
  },
  {
    "code" : "22938773000156",
    "display" : "PREFEITURA MUNICIPAL DE BREJO GRANDE DO ARAGUAIA"
  },
  {
    "code" : "25107657000183",
    "display" : "PREFEITURA MUNICIPAL DE TURVELANDIA"
  },
  {
    "code" : "17827858000127",
    "display" : "PREFEITURA MUNICIPAL DE GRUPIARA"
  },
  {
    "code" : "08088254000115",
    "display" : "PREFEITURA MUNICIPAL DE CARNAUBA DOS DANTAS"
  },
  {
    "code" : "94704004000102",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE BARRA FUNDA"
  },
  {
    "code" : "25063926000157",
    "display" : "PREFEITURA MUNICIPAL DE RIACHINHO"
  },
  {
    "code" : "18116152000110",
    "display" : "PREFEITURA MUNICIPAL DE INHAUMA"
  },
  {
    "code" : "77116663000109",
    "display" : "MUNICIPIO DE NOVA SANTA ROSA"
  },
  {
    "code" : "03501541000191",
    "display" : "PREFEITURA MUNICIPAL DE RIBAS DO RIO PARDO"
  },
  {
    "code" : "87613006000112",
    "display" : "PREFEITURA MUNICIPAL DE CAIBATE"
  },
  {
    "code" : "87246120000151",
    "display" : "MUNICIPIO DE ESTRELA"
  },
  {
    "code" : "44723740000121",
    "display" : "PREFEITURA MUNICIPAL DE ELIAS FAUSTO"
  },
  {
    "code" : "48452080000223",
    "display" : "CEREA CENTRO DE RECUPERACAO DO ALCOOLATRA SAO JM DA BARRA"
  },
  {
    "code" : "04530713000118",
    "display" : "PREFEITURA MUNICIPAL DE ATALAIA DO NORTE"
  },
  {
    "code" : "83102608000154",
    "display" : "PREFEITURA MUNICIPAL DE ALFREDO WAGNER"
  },
  {
    "code" : "08380701000105",
    "display" : "UNIMED NATAL SOCIEDADE COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "87612735000154",
    "display" : "SAMU 192"
  },
  {
    "code" : "87613642000144",
    "display" : "SECRETARIA MUNICIPAL DA SAUDE SAO PAULO DAS MISSOES"
  },
  {
    "code" : "01126341000170",
    "display" : "PREFEITURA MUNICIPAL DE MONTE ALEGRE DE GOIAS"
  },
  {
    "code" : "02644600000118",
    "display" : "MR DIAGNOSTICOS LTDA"
  },
  {
    "code" : "10441099000110",
    "display" : "PREFEITURA MUNICIPAL DE XAVANTINA"
  },
  {
    "code" : "75845511000103",
    "display" : "PREFEITURA MUNICIPAL DE LUPIONOPOLIS"
  },
  {
    "code" : "03112386000111",
    "display" : "AGENCIA NACIONAL DE VIGILANCIA SANITARIA"
  },
  {
    "code" : "13110903000177",
    "display" : "PREFEITURA MUNICIPAL DE BREJO GRANDE"
  },
  {
    "code" : "18025965000102",
    "display" : "PREFEITURA MUNICIPAL DE PARAISOPOLIS"
  },
  {
    "code" : "22588461000160",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "46631248000151",
    "display" : "PREFEITURA MUNICIPAL DE SAO LUIS DO PARAITINGA"
  },
  {
    "code" : "76178029000120",
    "display" : "MUNICIPIO DE INACIO MARTINS"
  },
  {
    "code" : "73449977000164",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE COSTA OESTE DO PARANA"
  },
  {
    "code" : "78101821000101",
    "display" : "MUNICIPIO DE VERA CRUZ DO OESTE"
  },
  {
    "code" : "03501491000142",
    "display" : "PREFEITURA MUNICIPAL DE BANDEIRANTE"
  },
  {
    "code" : "19718394000146",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DOS MONTES"
  },
  {
    "code" : "20356754000196",
    "display" : "PREFEITURA MUNICIPAL DE SAO BRAS SUACUI"
  },
  {
    "code" : "19630708000154",
    "display" : "CENTRO MEDICO PEDIATRICO DE ITABUNA LTDA"
  },
  {
    "code" : "07146301000177",
    "display" : "PREF M CHAVAL"
  },
  {
    "code" : "08004525000107",
    "display" : "PREFEITURA MUNICIPAL DE IELMO MARINHO"
  },
  {
    "code" : "83009902000116",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01613128000193",
    "display" : "PREFEITURA MUNICIPAL DE VARGEM ALEGRE"
  },
  {
    "code" : "28531762000133",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ARARUAMA"
  },
  {
    "code" : "01615314000161",
    "display" : "PREFEITURA MUNICIPAL DE MONTE ALEGRE DOS CAMPOS"
  },
  {
    "code" : "08162869000144",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA SALGADA"
  },
  {
    "code" : "08159071000143",
    "display" : "PREFEITURA MUNICIPAL DE JAPI"
  },
  {
    "code" : "83074310000188",
    "display" : "POSTO DE SAUDE NOSSA SENHORA DE LOURDES"
  },
  {
    "code" : "95640736000130",
    "display" : "PREFEITURA MUNICIPAL DE VILA ALTA"
  },
  {
    "code" : "76206473000101",
    "display" : "PREFEITURA MUNICIPAL DE CEU AZUL"
  },
  {
    "code" : "76235738000108",
    "display" : "MUNICIPIO DE ITAMBARACA"
  },
  {
    "code" : "76245042000154",
    "display" : "PREFEITURA MUNICIPAL DE JATAIZINHO"
  },
  {
    "code" : "76404136000129",
    "display" : "PREFEITURA MUNICIPAL DE MARILUZ"
  },
  {
    "code" : "09277224000110",
    "display" : "PREFEITURA MUNICIPAL DE PONTA GROSSA"
  },
  {
    "code" : "76245059000101",
    "display" : "PREFEITURA MUNICIPAL DE PRIMEIRO DE MAIO"
  },
  {
    "code" : "77066561000118",
    "display" : "LABORATORIO DE ANALISES CLINICAS SAO JOSE LTDA"
  },
  {
    "code" : "02564457000154",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E ASSISTENCIA SOCIAL"
  },
  {
    "code" : "38518197000128",
    "display" : "LABORATORIO DE ANALISES CLINICAS CAROLINO NEVES LTDA"
  },
  {
    "code" : "10517563000105",
    "display" : "MUNICIPIO DE MIRAIMA"
  },
  {
    "code" : "80257355000108",
    "display" : "UNIVERSIDADE ESTADUAL DE PONTA GROSSA"
  },
  {
    "code" : "76978519000100",
    "display" : "PM DE TAMBOARA"
  },
  {
    "code" : "28674489000104",
    "display" : "SOCIEDADE BARRAMANSENSE DE ENSINO SUPERIOR"
  },
  {
    "code" : "37420650000104",
    "display" : "PREFEITURA MUCNICIPAL DE LAJEADO"
  },
  {
    "code" : "76172907000108",
    "display" : "MUNICIPIO DE PITANGA"
  },
  {
    "code" : "24851487000184",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE CASEARA"
  },
  {
    "code" : "04216593000189",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO LIMPO DE GOIAS"
  },
  {
    "code" : "05929042000125",
    "display" : "SECRETARIA DE ESTADO DE ADMINISTRACAO PENITENCIARIA SEAP"
  },
  {
    "code" : "05054952000101",
    "display" : "SECRETARIA DE ESTADO DE SEGURANCA PUBLICA E DEFESA SOCIAL"
  },
  {
    "code" : "46935763000125",
    "display" : "PREFEITURA MUNICIPAL DE PLANALTO"
  },
  {
    "code" : "02321216000184",
    "display" : "MUNICIPIO DE SAO JOAO DA VARJOTA SECRETARIA DE SAUDE"
  },
  {
    "code" : "18940098000122",
    "display" : "MUNICIPIO DE BUENO BRANDAO"
  },
  {
    "code" : "88186424000133",
    "display" : "PREFEITURA MUNICIPAL DE ILOPOLIS"
  },
  {
    "code" : "46187506000152",
    "display" : "MUNICIPIO DE GUARANTA"
  },
  {
    "code" : "33262536000134",
    "display" : "PREFEITURA MUNICIPAL DE RIO DA CONCEICAO"
  },
  {
    "code" : "76288760000108",
    "display" : "MUNICIPIO DE ROLANDIA"
  },
  {
    "code" : "18114231000191",
    "display" : "MUNICIPIO DE SAO FRANCISCO DO GLORIA"
  },
  {
    "code" : "00530493000171",
    "display" : "DISTRITO SANITARIO ESPECIAL INDIGENA VILHENA"
  },
  {
    "code" : "18315234000193",
    "display" : "PREFEITURA MUNICIPAL DE MARTINHO CAMPOS"
  },
  {
    "code" : "18307462000111",
    "display" : "MUNICIPIO DE SANTA EFIGENIA DE MINAS"
  },
  {
    "code" : "13806237000106",
    "display" : "PREFEITURA MUNICIPAL DE POJUCA"
  },
  {
    "code" : "59104901000176",
    "display" : "PREVSAUDE ASSOCIACAO DE ASSISTENCIA MEDICA PRIVADA"
  },
  {
    "code" : "51622140000132",
    "display" : "LABORATORIO OSWALDO CRUZ LTDA"
  },
  {
    "code" : "80911936000103",
    "display" : "CENTRAL DE REGULACAO DO ACESSO"
  },
  {
    "code" : "82777343000121",
    "display" : "PREFEITURA MUNICIPAL DE BOM RETIRO"
  },
  {
    "code" : "18675934000199",
    "display" : "PREFEITURA MUNICIPAL DE MUNHOZ"
  },
  {
    "code" : "00394544002552",
    "display" : "INSTITUTO EVANDRO CHAGAS"
  },
  {
    "code" : "01612596000143",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE MURICI DOS PORTELAS"
  },
  {
    "code" : "06421119000114",
    "display" : "PREFEITURA MUNICIPAL DE SAO VICENTE FERRER"
  },
  {
    "code" : "13634993000103",
    "display" : "MUNICIPIO DE ITAPEBI"
  },
  {
    "code" : "02031332000169",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DO MEDIO PIRACICABA"
  },
  {
    "code" : "62289038000183",
    "display" : "INSTITUTO CUBATENSE DE ANALISES CLINICAS SC LTDA"
  },
  {
    "code" : "76167717000194",
    "display" : "PREFEITURA MUNICIPAL DE PINHALAO"
  },
  {
    "code" : "39385927000203",
    "display" : "PREFEITURA MUNICIPAL DE MARECHAL FLORIANO"
  },
  {
    "code" : "01566620000155",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE TIGRINHOS"
  },
  {
    "code" : "13765219000123",
    "display" : "MUNICIPIO DE MARCIONILIO SOUZA"
  },
  {
    "code" : "46189718000179",
    "display" : "PREFEITURA MUNICIPAL DE PEDERNEIRAS"
  },
  {
    "code" : "28135408000190",
    "display" : "LABORATORIO CAPIXABA DE ANALISES CLINICAS S S LTDA"
  },
  {
    "code" : "18320564000177",
    "display" : "LABORATORIO SANTA MARIA PATOLOGIA S C LTDA"
  },
  {
    "code" : "18602086000198",
    "display" : "PREFEITURA MUNICIPAL DE SAO GONCALO DO ABAETE"
  },
  {
    "code" : "00394452053991",
    "display" : "COMANDO DE FRONTEIRA RIO NEGRO 5 BIS"
  },
  {
    "code" : "03231879000170",
    "display" : "DEPARTAMENTO DE SAUDE DE CURRALINHOS"
  },
  {
    "code" : "18039503000136",
    "display" : "PREFEITURA MUNICIPAL DE PASSA TEMPO"
  },
  {
    "code" : "03779133000104",
    "display" : "SERVICO SOCIAL DA INDUSTRIA"
  },
  {
    "code" : "76105527000142",
    "display" : "PREFEITURA MUNICIPAL DE BALSA NOVA"
  },
  {
    "code" : "95642286000115",
    "display" : "PREFEITURA MUNICIPAL DE ANGULO"
  },
  {
    "code" : "44229805000187",
    "display" : "PREFEITURA MUNICIPAL DE CASSIA DOS COQUEIROS"
  },
  {
    "code" : "45323698000114",
    "display" : "PREFEITURA MUNICIPAL DE BURITIZAL"
  },
  {
    "code" : "08907776000100",
    "display" : "POLICIA MILITAR DO ESTADO DA PARAIBA"
  },
  {
    "code" : "44496313000158",
    "display" : "PREFEITURA MUNICIPAL DE ITAJU"
  },
  {
    "code" : "56271083000108",
    "display" : "POLICLINICAHOSPITAL AUGUSTO BARREIRA SC LTDA"
  },
  {
    "code" : "46634465000103",
    "display" : "MUNICIPIO DE TAPIRAI"
  },
  {
    "code" : "76689835000162",
    "display" : "LIGA DAS SENHORAS CATOLICAS DE CURITIBA"
  },
  {
    "code" : "81392656000107",
    "display" : "GODOY MOREIRA PREFEITURA MUNICIPAL"
  },
  {
    "code" : "08110991000177",
    "display" : "PREFEITURA MUNICIPAL DE GALINHOS"
  },
  {
    "code" : "76205681000196",
    "display" : "PREFEITURA MUNICIPAL DE RENASCENCA"
  },
  {
    "code" : "01958265000160",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "02042022000140",
    "display" : "SMS GUADALUPE"
  },
  {
    "code" : "27052810000148",
    "display" : "ECOR ECOCARDIOGRAFIA LTDA"
  },
  {
    "code" : "00507533000164",
    "display" : "LABORATORIO IMUNO LTDA"
  },
  {
    "code" : "46717104000112",
    "display" : "PREFEITURA MUNICIPAL DE BOA ESPERANCA DO SUL"
  },
  {
    "code" : "68703834000105",
    "display" : "ACADEMIA DA SAUDE DE TUNAS DO PARANA"
  },
  {
    "code" : "01631604000107",
    "display" : "UNIDADE BASICA DE SAUDE GERALDO BULHOES BARROS"
  },
  {
    "code" : "16448870000168",
    "display" : "MUNICIPIO DE ANDORINHA"
  },
  {
    "code" : "94704103000186",
    "display" : "MUNICIPIO DE RIO DOS INDIOS"
  },
  {
    "code" : "63761977000141",
    "display" : "PREFEITURA MUNICIPAL DE RIO CRESPO"
  },
  {
    "code" : "75371401000157",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE RONCADOR"
  },
  {
    "code" : "18244384000153",
    "display" : "MUNICIPIO DE ITUTINGA"
  },
  {
    "code" : "24851461000136",
    "display" : "MUNICIPIO DE DIVINOPOLIS DO TOCANTINS"
  },
  {
    "code" : "03809307000126",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE FONTE BOA"
  },
  {
    "code" : "25063876000108",
    "display" : "PREFEITURA MUNICIPAL DE MURICILANDIA"
  },
  {
    "code" : "96291141000180",
    "display" : "SAO PAULO SECRETARIA DA ADMINISTRACAO PENITENCIARIA"
  },
  {
    "code" : "93856862000100",
    "display" : "ACADEMIA DE SAUDE"
  },
  {
    "code" : "25086638000118",
    "display" : "PREFEITURA MUNICIPAL DE APARECIDA DO RIO NEGRO"
  },
  {
    "code" : "94721388000163",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "25437484000161",
    "display" : "UNIVERSIDADE FEDERAL DO TRIANGULO MINEIRO"
  },
  {
    "code" : "00333678000196",
    "display" : "ARSS ASSOCIACAO REGIONAL DE SAUDE DO SUDOESTE CAPS"
  },
  {
    "code" : "75680025000182",
    "display" : "PREFEITURA MUNICIPAL DE PALMITAL"
  },
  {
    "code" : "79322988000165",
    "display" : "ASSOC PARAN P O DESENV POTENCIAL HUMANO APADEH"
  },
  {
    "code" : "02742326000110",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "92453810000111",
    "display" : "PREFEITURA MUNICIPAL DE TRES ARROIOS"
  },
  {
    "code" : "07732948000180",
    "display" : "HOSPITAL DA FACE LTDA"
  },
  {
    "code" : "03347119000123",
    "display" : "SECRETARIA DE SAUDE DE DOM AQUINO"
  },
  {
    "code" : "08095473000121",
    "display" : "UNIDADE BASICA DE SAUDE PSF II"
  },
  {
    "code" : "43337682000135",
    "display" : "ASSOCIACAO PARA VALORIZACAO DE PESSOAS COM DEFICIENCIA"
  },
  {
    "code" : "55750301000124",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DE PENAPOLIS"
  },
  {
    "code" : "40258824000180",
    "display" : "CLINICA DE DIAGNOSTICO EM GO LTDA"
  },
  {
    "code" : "14217343000117",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "87613121000197",
    "display" : "PREFEITURA MUN DE MIRAGUAI"
  },
  {
    "code" : "00412761000150",
    "display" : "LABORATORIO SANDRINI S S LTDA"
  },
  {
    "code" : "67160481000173",
    "display" : "PREFEITURA MUNICIPAL DE TUIUTI"
  },
  {
    "code" : "05626697000124",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SOUSA"
  },
  {
    "code" : "03239043000112",
    "display" : "PREFEITURA MUNICIPAL DE PARANAITA"
  },
  {
    "code" : "50795566000125",
    "display" : "BANCO DE OLHOS DE SOROCABA SC"
  },
  {
    "code" : "33683822000173",
    "display" : "PREFEITURA MUNICIPAL DE NOVA BANDEIRANTES"
  },
  {
    "code" : "27167360000139",
    "display" : "PREFEITURA MUNICIPAL DE BOM JESUS DO NORTE"
  },
  {
    "code" : "49881147000127",
    "display" : "ULTRARAD SERVICO RADIOLOGICO SC LTDA"
  },
  {
    "code" : "01362680000156",
    "display" : "MUNICIPIO DE ALTO TAQUARI"
  },
  {
    "code" : "08889826000246",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PEDRA BRANCA"
  },
  {
    "code" : "75743567000157",
    "display" : "MUNICIPIO DE ABATIA"
  },
  {
    "code" : "02389819000118",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "02596292000100",
    "display" : "SMS DE SANTA LUZ"
  },
  {
    "code" : "75971010000173",
    "display" : "PM DE MARILENA"
  },
  {
    "code" : "17332026000130",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "95990180000102",
    "display" : "PREFEITURA MUNICIPAL DE AGUAS FRIAS"
  },
  {
    "code" : "80912108000190",
    "display" : "MUNICIPIO DE BELMONTE"
  },
  {
    "code" : "95990198000104",
    "display" : "PREFEITURA MUNICIPAL DE CORDILHEIRA ALTA"
  },
  {
    "code" : "01612527000130",
    "display" : "PREFEITURA MUNIICIPAL DE BARRA BONITA"
  },
  {
    "code" : "15234123000164",
    "display" : "INSTITUTO BAIANO DE ORTOPEDIA E TRAUMATOLOGIA"
  },
  {
    "code" : "02593588000160",
    "display" : "MUNICIPIO SIGEFRETO PACHECO SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01933070000165",
    "display" : "SMS DE LAGOA DO PIAUI"
  },
  {
    "code" : "51848943000100",
    "display" : "PREFFEITURA MUNICIPAL DE MACAUBAL"
  },
  {
    "code" : "18338236000106",
    "display" : "PREFEITURA MUNICIPAL DE PIAU"
  },
  {
    "code" : "60123064000101",
    "display" : "PREFEITURA MUNICIPAL DE BOM SUCESSO DE ITARARE"
  },
  {
    "code" : "44882223000103",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE NOVA GUATAPORANGA"
  },
  {
    "code" : "45746112000124",
    "display" : "PREFEITURA MUNICIPAL DE GUZOLANDIA"
  },
  {
    "code" : "13848973000127",
    "display" : "MUNICIPIO DE MARAU"
  },
  {
    "code" : "92242080000100",
    "display" : "AMBULATORIO DA FACULDADE DE ODONTOLOGIA UFPEL"
  },
  {
    "code" : "12764809000179",
    "display" : "LUIS C SALES A MELO"
  },
  {
    "code" : "32846347000146",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DO SAO FRANCISCO"
  },
  {
    "code" : "13110218000140",
    "display" : "PREFEITURA MUNICIPAL DE SANTO AMARO DAS BROTAS"
  },
  {
    "code" : "76970318000167",
    "display" : "PM DE INAJA"
  },
  {
    "code" : "75738484000170",
    "display" : "PREFEITURA MUNICIPAL DE IPORA"
  },
  {
    "code" : "01612848000134",
    "display" : "PREFEITURA MUNICIPAL DE FERNAO"
  },
  {
    "code" : "89971782000110",
    "display" : "PREFEITURA MUNICIPAL DE ENTRE IJUIS"
  },
  {
    "code" : "06870091000100",
    "display" : "ACAO SOCIAL ARQUIDIOCESANA ASA"
  },
  {
    "code" : "91693309000160",
    "display" : "PREFEITURA MUNICIPAL DE BROCHIER"
  },
  {
    "code" : "93592715000161",
    "display" : "PREFEITURA MUNICIPAL SAO PEDRO DO BUTIA"
  },
  {
    "code" : "87612743000109",
    "display" : "PREFEITURA MUNICIPAL DE ESPUMOSO"
  },
  {
    "code" : "88254883000107",
    "display" : "MUNICIPIO DE ESTANCIA VELHA"
  },
  {
    "code" : "41522350000103",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "06636807000100",
    "display" : "PM PRATA DO PIAUI"
  },
  {
    "code" : "01740489000109",
    "display" : "PREFEITURA MUNICIPAL DE SITIO DABADIA"
  },
  {
    "code" : "02320364000184",
    "display" : "PREFEITURA MUNICIPAL DE AURILANDIA"
  },
  {
    "code" : "81478059000191",
    "display" : "PREF MUNIC DE ALTONIA"
  },
  {
    "code" : "14726175000195",
    "display" : "UNIDADE MOVEL DE SAUDE II"
  },
  {
    "code" : "18558072000114",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO NEPOMUCENO"
  },
  {
    "code" : "54409461000141",
    "display" : "INSTITUTO EDUCACIONAL PIRACICABANO"
  },
  {
    "code" : "27148337000105",
    "display" : "ORTOCLIN SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "75731000000160",
    "display" : "PREFEITURA MUNICIPAL DE FLORAI"
  },
  {
    "code" : "92453828000113",
    "display" : "PREFEITURA MUNICIPAL DE EREBANGO"
  },
  {
    "code" : "94577590000163",
    "display" : "PREFEITURA MUNICIPAL DE MATO LEITAO"
  },
  {
    "code" : "88363072000144",
    "display" : "PREFEITURA MUNICIPAL DE ARROIO DOS RATOS"
  },
  {
    "code" : "87502894000104",
    "display" : "PREFEITURA MUNICIPAL DE NOVA BASSANO"
  },
  {
    "code" : "18348730000143",
    "display" : "PREFEITURA MUNICIPAL DE VIRGEM DA LAPA"
  },
  {
    "code" : "12200317000150",
    "display" : "PREFEITURA MUNICIPAL DE SANTA LUZIA DO NORTE"
  },
  {
    "code" : "13764659000166",
    "display" : "MUNICIPIO DE JIQUIRICA"
  },
  {
    "code" : "02516071000177",
    "display" : "S O S RESGATE LTDA"
  },
  {
    "code" : "46634499000270",
    "display" : "VIGILANCIA EPIDEMIOLOGICA DE BOITUVA"
  },
  {
    "code" : "04263331000175",
    "display" : "PREFEITURA MUNICIPAL DE CODAJAS"
  },
  {
    "code" : "29138369000147",
    "display" : "PREFEITURA MUNICIPAL DE TERESOPOLIS"
  },
  {
    "code" : "15102288000182",
    "display" : "CONSTRUTORA NORBERTO ODEBRECHT SA"
  },
  {
    "code" : "02534762000101",
    "display" : "SMS E ASSISTENCIA SOCIAL"
  },
  {
    "code" : "01440598000100",
    "display" : "CENTRO MEDICO DE IMUNOLOGIA E DIAGNOSTICO SC LTDA"
  },
  {
    "code" : "63893929000107",
    "display" : "PREFEITURA MUNICIPAL DE PEDRANOPOLIS"
  },
  {
    "code" : "59858134000190",
    "display" : "PREFEITURA MUNICIPAL DE PARISI"
  },
  {
    "code" : "18404988000110",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO DIVINO"
  },
  {
    "code" : "00812837000135",
    "display" : "SEDIM SERVICOS DE DIAGNOSTICO POR IMAGEM DE MURIAE LTDA"
  },
  {
    "code" : "82939471000124",
    "display" : "PREFEITURA MUNICIPAL DE LACERDOPOLIS"
  },
  {
    "code" : "20773214000108",
    "display" : "CLINICA DE FISIOTERAPIA MARIA DE ALMEIDA SANTOS"
  },
  {
    "code" : "03763314000134",
    "display" : "CENTRO MEDICO NUCLEAR DE VOLTA REDONDA CINTIMED LTDA"
  },
  {
    "code" : "07963739000148",
    "display" : "PREF M ITATIRA"
  },
  {
    "code" : "13677687000146",
    "display" : "MUNICIPIO DE MORTUGABA"
  },
  {
    "code" : "06003891000116",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE JUSCELINO"
  },
  {
    "code" : "12420226000120",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE NOVA ITARANA"
  },
  {
    "code" : "01612820000105",
    "display" : "PREFEITURA MUNICIPAL DE TALISMA"
  },
  {
    "code" : "16418683000131",
    "display" : "MUNICIPIO DE RIBEIRAO DO LARGO"
  },
  {
    "code" : "00163055000112",
    "display" : "PREFEITURA MUNICIPAL DE MUNDO NOVO"
  },
  {
    "code" : "45353315000150",
    "display" : "PREFEITURA MUNICIPAL DE JERIQUARA"
  },
  {
    "code" : "27174069000198",
    "display" : "PREFEITURA MUNICIPAL DE MUCURICI"
  },
  {
    "code" : "02449545000105",
    "display" : "SOARES E PIMENTA SC LTDA"
  },
  {
    "code" : "05505616000138",
    "display" : "ASSOCIACAO DE PARENTES E AMIGOS DA SAUDE MENTAL N S SOCORRO"
  },
  {
    "code" : "01612320000165",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE MEDICI"
  },
  {
    "code" : "16444069000144",
    "display" : "MUNICIPIO DE NOVA FATIMA"
  },
  {
    "code" : "50459239000100",
    "display" : "VIVALLE SERVICOS DE SAUDE LTDA"
  },
  {
    "code" : "01612570000103",
    "display" : "SMS CAMPO GRANDE DO PIAUI"
  },
  {
    "code" : "01613663000144",
    "display" : "MUNICIPIO DE SOSSEGO"
  },
  {
    "code" : "08740102000236",
    "display" : "MUNICIPIO DE OLIVEDOS"
  },
  {
    "code" : "04621115000154",
    "display" : "INSTITUTO HORIZONTE LTDA"
  },
  {
    "code" : "87613097000196",
    "display" : "PREFEITURA MUNICIPAL DE SAO MARTINHO"
  },
  {
    "code" : "14418667000113",
    "display" : "COORDENADORIA DE VIGILANCIA SANITARIA"
  },
  {
    "code" : "02260901000148",
    "display" : "PAT PATOLOGIA CLINICA LTDA"
  },
  {
    "code" : "45279627000161",
    "display" : "PREFEITURA MUNICIPAL DE PIRACAIA"
  },
  {
    "code" : "05813285000101",
    "display" : "OFTALMOCENTER CLINICA DE OFTALMOLOGIA LTDA"
  },
  {
    "code" : "03061303000102",
    "display" : "CENTRO UNIVERSITARIO DE ADAMANTINA UNIFAI"
  },
  {
    "code" : "01624729000100",
    "display" : "PREFEITURA MINICIPAL DE VALE VERDE"
  },
  {
    "code" : "95589255000148",
    "display" : "UAPSF BOA ESPERANCA DO IGUACU"
  },
  {
    "code" : "01612853000147",
    "display" : "PREFEITURA MUNICIPAL DE ARCO IRIS"
  },
  {
    "code" : "57264517000105",
    "display" : "PREFEITURA MUNICIPAL DE CANITAR"
  },
  {
    "code" : "05497410000103",
    "display" : "TFD INTERMUNICIPAL DE CONCEICAO"
  },
  {
    "code" : "01763622000134",
    "display" : "MUNICIPIO DE URUTAI"
  },
  {
    "code" : "76217017000167",
    "display" : "PREFEITURA MUNICIPAL DE BOA ESPERANCA"
  },
  {
    "code" : "01300094000187",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE RIANAPOLIS"
  },
  {
    "code" : "92005545000109",
    "display" : "PREFEITURA MUNICIPAL DE CERRO GRANDE"
  },
  {
    "code" : "07141411000146",
    "display" : "FUNDACAO DE VIGILANCIA EM SAUDE DO AMAZONAS DRA ROSEMARY CO"
  },
  {
    "code" : "14105217000170",
    "display" : "MUNICIPIO DE MALHADA"
  },
  {
    "code" : "47673793000173",
    "display" : "ASSOCIACAO FUNDO DE INCENTIVO A PSICOFARMACOLOGIA"
  },
  {
    "code" : "27192590000158",
    "display" : "HOSPITAL INFANTIL FRANCISCO DE ASSIS"
  },
  {
    "code" : "51892396000160",
    "display" : "CEMEDI CENTRO MEDICO DE DIAGNOSTICO POR IMAGEM S S"
  },
  {
    "code" : "58625344000176",
    "display" : "DR GHELFOND DIAGNOSTICO MEDICO LTDA"
  },
  {
    "code" : "92324748000168",
    "display" : "EFS BRASINO"
  },
  {
    "code" : "01601857000120",
    "display" : "PREFEITURA MUNICIPAL DE ESTRELA VELHA"
  },
  {
    "code" : "33663683000116",
    "display" : "UNIVERSIDADE FEDERAL DO RIO DE JANEIRO"
  },
  {
    "code" : "11208165000170",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "20148953000109",
    "display" : "SIDERURGIA SANTO ANTONIO LTDA"
  },
  {
    "code" : "06651616000109",
    "display" : "PREFEITURA MUNICIPAL DE SAO RAIMUNDO DAS MANGABEIRAS"
  },
  {
    "code" : "45138336000153",
    "display" : "PREFEITURA MUNICIPAL SANTA RITA D OESTE"
  },
  {
    "code" : "16412017000196",
    "display" : "MUNICIPIO DE VEREDA"
  },
  {
    "code" : "05084690000632",
    "display" : "GEBRAMED COMERCIO E REPRESENTACOES LTDA"
  },
  {
    "code" : "17702515000136",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DE CATAGUASES"
  },
  {
    "code" : "35101369000175",
    "display" : "MUNICIPIO DE SAO JOAO BATISTA"
  },
  {
    "code" : "08865628000161",
    "display" : "PREFEITURA MUNICIPAL DE ITATUBA"
  },
  {
    "code" : "44659076000107",
    "display" : "MUNICIPIO DE ANALANDIA"
  },
  {
    "code" : "43202472000130",
    "display" : "UNIMED PAULISTANA SOC COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "87613212000122",
    "display" : "ESF 2 CORONEL FINZITO"
  },
  {
    "code" : "06554240000386",
    "display" : "SMS DE SANTA FILOMENA"
  },
  {
    "code" : "08960773000121",
    "display" : "FUNDO MUNICIPAL DE SAUDE SAO BENTO DO UNA"
  },
  {
    "code" : "00794962000160",
    "display" : "CONSORCIO INTERMUN DE SAUDE DA M DO VALE DO SUACUI"
  },
  {
    "code" : "01612500000147",
    "display" : "MUNICIPIO DE PONTO CHIQUE"
  },
  {
    "code" : "02296323000108",
    "display" : "SMS DE CAPITAO DE CAMPOS"
  },
  {
    "code" : "08168940000104",
    "display" : "MUNICIPIO DE VARZEA"
  },
  {
    "code" : "94444122000110",
    "display" : "PREFEITURA MUNICIPAL DE QUEVEDOS"
  },
  {
    "code" : "18349910000140",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE JACINTO"
  },
  {
    "code" : "14530768000181",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICROREGIAO DE QUIXADA"
  },
  {
    "code" : "07218763000152",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE AROEIRAS DO ITAIM"
  },
  {
    "code" : "11436747000103",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE JUAZEIRO DO NO"
  },
  {
    "code" : "12768835000175",
    "display" : "CONSORCIO PUBLICO DE SAUDE INTERFED DO VALE DO CURU CISVALE"
  },
  {
    "code" : "75697094000107",
    "display" : "PREFEITURA MUNICIPAL DE TOMAZINA"
  },
  {
    "code" : "44447126000184",
    "display" : "PREFEITURA MUNICIPAL DE ITAPURA"
  },
  {
    "code" : "04216132000106",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE BOA VISTA DO CADEADO"
  },
  {
    "code" : "55401178000136",
    "display" : "FUNDACAO INSTITUTO DE PESQUISA E EST DE DIAG POR IMAGEM"
  },
  {
    "code" : "04469381000103",
    "display" : "SANTOS LEAL SERVICOS MEDICOS DE IMAGENS LTDA"
  },
  {
    "code" : "01740455000106",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ALTO PARAISO DE GOIAS"
  },
  {
    "code" : "95640124000148",
    "display" : "PREFEITURA MUNICIPAL DE FAROL"
  },
  {
    "code" : "87614269000146",
    "display" : "PREFEITURA MUNICIPAL DE SERTAO"
  },
  {
    "code" : "58987629000157",
    "display" : "PREFEITURA MUNICIPAL DE ALUMINIO"
  },
  {
    "code" : "17080078004587",
    "display" : "FUNDACAO PRESIDENTE ANTONIO CARLOS"
  },
  {
    "code" : "01614019000190",
    "display" : "PREFEITURA MUNICIPAL DE TREVISO"
  },
  {
    "code" : "08886947000153",
    "display" : "EMULTI DE CURRAL VELHO"
  },
  {
    "code" : "09074592000160",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "42065698000173",
    "display" : "CLINICA DE OLHOS SANTA TEREZINHA LTDA"
  },
  {
    "code" : "14711428000157",
    "display" : "CLINICA DE FISIOTERAPIA DE SAO JOAQUIM LTDA"
  },
  {
    "code" : "15153745000168",
    "display" : "INSTITUTO DE ONCOHEMATOLOGIA PEDIATRICO DA BAHIA"
  },
  {
    "code" : "97453120000186",
    "display" : "CLINICA VASCULAR DE ROBERTO PASTOR RUBEIZ LTDA"
  },
  {
    "code" : "13407267000140",
    "display" : "CLIMPEGI CLINICA MEDICA PEDIATRICA E GINECOLOGICA SC"
  },
  {
    "code" : "78509072000156",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MAREMA"
  },
  {
    "code" : "05946994000157",
    "display" : "ASSISCLIN CLINICA DE ASSISTENCIA POPULAR LTDA"
  },
  {
    "code" : "75214205000179",
    "display" : "CLINICA DE DOENCAS RENAIS LTDA"
  },
  {
    "code" : "02092457000107",
    "display" : "CENTRO DE DIAGNOSTICOS PROVIDENCIA LTDA"
  },
  {
    "code" : "87612792000133",
    "display" : "PREFEITURA MUNICIPAL DE TUCUNDUVA"
  },
  {
    "code" : "01599409000139",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE CAPAO ALTO"
  },
  {
    "code" : "95990230000151",
    "display" : "PREFEITURA MUNICIPAL DE IRATI"
  },
  {
    "code" : "25004532000128",
    "display" : "PREFEITURA MUNICIPAL DE CACHOEIRA DA PRATA"
  },
  {
    "code" : "18398966000194",
    "display" : "PREFEITURA MUNICIPAL DE SERRA DOS AIMORES"
  },
  {
    "code" : "01610566000106",
    "display" : "UBS LEOPOLDO JOSE DE FARIAS"
  },
  {
    "code" : "03963314000188",
    "display" : "POLI CLINICA LTDA EPP"
  },
  {
    "code" : "82892266000150",
    "display" : "PREFEITURA MUNICIPAL DE AGUAS MORNAS"
  },
  {
    "code" : "01612836000100",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PRINCESA"
  },
  {
    "code" : "91693317000106",
    "display" : "PREFEITURA MUNICIPAL DE PAVERAMA"
  },
  {
    "code" : "91995373000103",
    "display" : "PREFEITURA MUNICIPAL DE SANTA MARIA DO HERVAL"
  },
  {
    "code" : "65712069000193",
    "display" : "PREFEITURA MUNICIPAL DE MESOPOLIS"
  },
  {
    "code" : "90152299000192",
    "display" : "PREFEITURA MUNICIPAL DE AMARAL FERRADOR"
  },
  {
    "code" : "01607619000121",
    "display" : "PREFEITURA MUNICIPAL DE MARQUES DE SOUZA"
  },
  {
    "code" : "83102624000147",
    "display" : "PREFEITURA MUNICIPAL DE AURORA"
  },
  {
    "code" : "84723030000116",
    "display" : "PREFEITURA MUNICIPAL DE PRIMAVERA DE RONDONIA"
  },
  {
    "code" : "11335738000126",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ITATIRA"
  },
  {
    "code" : "88224712000135",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE MUCUM"
  },
  {
    "code" : "01611117000174",
    "display" : "PREFEITURA MUNICIPAL DE VESPASIANO CORREA"
  },
  {
    "code" : "04217860000132",
    "display" : "PREFEITURA MUNICIPAL DE COQUEIRO BAIXO"
  },
  {
    "code" : "01613360000121",
    "display" : "PREFEITURA MUNICIPAL DE DOUTOR RICARDO"
  },
  {
    "code" : "88117726000150",
    "display" : "PREFEITURA MUNICIPAL DE GENERAL CAMARA"
  },
  {
    "code" : "36901264000244",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "72082043000174",
    "display" : "LABAN LABORATORIO DE ANALISES CLINICAS LTDA"
  },
  {
    "code" : "01613119000100",
    "display" : "PREFEITURA MUNICIPAL DE UNISTALDA"
  },
  {
    "code" : "04866653000109",
    "display" : "SINDICATO DOS TRABALHADORES RURAIS DE BRAGANCA"
  },
  {
    "code" : "95782785000108",
    "display" : "PREFEITURA MUN MORRO GRANDE"
  },
  {
    "code" : "04387560000100",
    "display" : "CARDIO CLINICA TERRA LTDA"
  },
  {
    "code" : "01611339000197",
    "display" : "MUNICIPIO DE BALNEARIO PINHAL"
  },
  {
    "code" : "64924095000112",
    "display" : "SERMED SAUDE LTDA"
  },
  {
    "code" : "84306521000161",
    "display" : "PREFEITURA MUNICIPAL DE SANTA ROSA DO PURUS"
  },
  {
    "code" : "11651488000133",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "10072296000100",
    "display" : "INSTITUTO ALCIDES DANDRADE LIMA"
  },
  {
    "code" : "29466596000100",
    "display" : "CLINICA RADIOLOGICA MENEZES DA COSTA"
  },
  {
    "code" : "45600483000101",
    "display" : "SOCIEDADE CIVIL MEDICA DE RADIODIAGNOSTICO SC LTDA"
  },
  {
    "code" : "01497644000108",
    "display" : "MEG MED PRESTADORA DE SERVICOS ULTRA SONOGRAFICOS SC LTDA"
  },
  {
    "code" : "46227849000101",
    "display" : "PREFEITURA MUNICIPAL DE PONGAI"
  },
  {
    "code" : "90152950000124",
    "display" : "PREFEITURA MUNICIPAL DE ARAMBARE"
  },
  {
    "code" : "46044947000103",
    "display" : "INSTITUTO VOZZA DE MEDICINA E DIAGNOSE LTDA"
  },
  {
    "code" : "44925279000190",
    "display" : "PREFEITURA MUNICIPAL DE FLORA RICA"
  },
  {
    "code" : "11120612000134",
    "display" : "FARMACIA POPULAR DO BRASIL"
  },
  {
    "code" : "01566688000134",
    "display" : "PREFEITURA MUNICIPALDE SENADOR ALEXANDRE COSTA"
  },
  {
    "code" : "02660575000166",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ALEGRETE DO PIAUI"
  },
  {
    "code" : "17724162000175",
    "display" : "PREFEITURA MUNICIPAL DE MARIPA DE MINAS"
  },
  {
    "code" : "37942539000250",
    "display" : "FUNDO MUNICIPAL DE SAUDE APDA GO"
  },
  {
    "code" : "52382702000180",
    "display" : "PREFEITURA MUNICIPAL DE JABORANDI"
  },
  {
    "code" : "04996269001950",
    "display" : "LABCLIM DIAGNOSTICOS LABORATORIAIS LTDA"
  },
  {
    "code" : "07777639000127",
    "display" : "FUNDO MUNICIPAL DA SAUDE IPAMERI"
  },
  {
    "code" : "66234311000123",
    "display" : "PREFEITURA MUNICIPAL DE DIVISOPOLIS"
  },
  {
    "code" : "22855183000160",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "41342098000142",
    "display" : "PREFEITURA MUNICIPAL DE GRANJEIRO"
  },
  {
    "code" : "08739625000181",
    "display" : "PREFEITURA MUNICIPAL DE NOVA FLORESTA"
  },
  {
    "code" : "26245509000198",
    "display" : "SECRETARIA DE ESTADO DE SEGURANCA PUBLICA"
  },
  {
    "code" : "01613204000160",
    "display" : "PREFEITURA MUNICIPAL DE PINGO D AGUA"
  },
  {
    "code" : "60255791000122",
    "display" : "FUNDACAO DE HEMOCENTRO DE RIBEIRAO PRETO"
  },
  {
    "code" : "07443581000185",
    "display" : "FUNDACAO ALBERTO GERALDO DIAS"
  },
  {
    "code" : "33007337000180",
    "display" : "CLINICA SANTA MARTA LTDA FILIAL"
  },
  {
    "code" : "13754585000187",
    "display" : "LABORATORIO DE ANALISES CLINICAS EXEMPLOS LTDA"
  },
  {
    "code" : "06059505000108",
    "display" : "PREFEITURA MUNICIPAL DE CANDIDO MENDES"
  },
  {
    "code" : "12262721000159",
    "display" : "PREFEITURA MUNICIAPL DE FLEXEIRAS"
  },
  {
    "code" : "00745887000147",
    "display" : "CENTRO ONCOLOGICO DO VALE LTDA"
  },
  {
    "code" : "17754201000187",
    "display" : "PREFEITURA MUNICIPAL DE FELICIO DOS SANTOS"
  },
  {
    "code" : "01598548000148",
    "display" : "PREFEITURA MUNICIPAL DE LAJEADO NOVO"
  },
  {
    "code" : "12053489000149",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE JATAI"
  },
  {
    "code" : "13111224000112",
    "display" : "PREFEITURA MUNICIPAL DE ILHA DAS FLORES"
  },
  {
    "code" : "43586122000114",
    "display" : "INSTITUCAO PAULISTA ADVENTISTA DE EDUCACAO E ASSISTENCIA"
  },
  {
    "code" : "08100676000169",
    "display" : "HOSPITAL ALVORADA TAQUATINGA LTDA"
  },
  {
    "code" : "12238888000184",
    "display" : "PREFEITURA MUNICIPAL DE PARNAMIRIM"
  },
  {
    "code" : "60121381000199",
    "display" : "SERVICOS INTEGRADOS DE ANALISES S S LTDA"
  },
  {
    "code" : "00837727000128",
    "display" : "SUZAN CLIN MEDICINA S C LTDA"
  },
  {
    "code" : "11185243000168",
    "display" : "DN DA SILVA ME"
  },
  {
    "code" : "46634408000116",
    "display" : "PREFEITURA MUNICIPAL DE ITAPORANGA"
  },
  {
    "code" : "76995463000100",
    "display" : "PREFEITURA MUNICIPAL DE VITORINO"
  },
  {
    "code" : "92601426000119",
    "display" : "MDR FISCHER CIA LTDA"
  },
  {
    "code" : "01612364000195",
    "display" : "PREFEITURA MUNICIPAL DE PASSA SETE"
  },
  {
    "code" : "78063732000118",
    "display" : "PREFEITURA MUNICIPAL DE FIGUEIRA"
  },
  {
    "code" : "56883820000123",
    "display" : "EMBRAMACO EMPBRAS MAT P CONSTR LTDA"
  },
  {
    "code" : "91693325000152",
    "display" : "MUNICIPIO DE BARAO"
  },
  {
    "code" : "33268475000112",
    "display" : "SOCIEDADE ITALIANA DE BENEFICENCIA E MUTUO SOCORRO"
  },
  {
    "code" : "66872888000160",
    "display" : "UNIMED DE MARILIA COOPERATIVA DE TRABALHOS MEDICOS"
  },
  {
    "code" : "02799000000129",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE LAGOA ALEGRE"
  },
  {
    "code" : "50817261000177",
    "display" : "LABORATORIO DE ANALISES CLINICAS NAKANO LTDA EPP"
  },
  {
    "code" : "07039240000149",
    "display" : "CENTRO MEDICO AQUARIUS SOCIEDADE SIMPLES"
  },
  {
    "code" : "17899717000110",
    "display" : "PREFEITURA MUNICIPAL DE ARCEBURGO"
  },
  {
    "code" : "87564381000110",
    "display" : "PREFEITURA MUNICIPAL DE IBIRUBA"
  },
  {
    "code" : "88496468000160",
    "display" : "PREFEITURA MUNICIPAL DE SANTA BARBARA DO SUL"
  },
  {
    "code" : "04215013000139",
    "display" : "MUNICIPIO DE CORONEL PILAR"
  },
  {
    "code" : "01610515000176",
    "display" : "PREFEITURA MUNICIPAL DE CRISTAL DO SUL"
  },
  {
    "code" : "00501277000106",
    "display" : "LABORATORIO DE ANALISES CLINICAS LTDA"
  },
  {
    "code" : "82815481000158",
    "display" : "PREFEITURA MUNICIPAL DE PIRATUBA"
  },
  {
    "code" : "22855159000120",
    "display" : "PREFEITURA MUNICIPAL DE CABIXI"
  },
  {
    "code" : "03527326000160",
    "display" : "CONSULTORIO MEDICO DR ROBERTO"
  },
  {
    "code" : "52562758000117",
    "display" : "ORGANIZACAO MOGIANA DE EDUCACAO E CULTURA SC LTDA"
  },
  {
    "code" : "04628723000190",
    "display" : "PREFEITURA MUNICIPAL DE AMATURA"
  },
  {
    "code" : "18188250000162",
    "display" : "PREFEITURA MUNICIPAL DE CRISTINA"
  },
  {
    "code" : "06201475000122",
    "display" : "CEOC CENTRO ESPECIALIZADO EM OTORRINOLARINGOLOGIA DE COTIA"
  },
  {
    "code" : "02317378000149",
    "display" : "PREFEITURA MUNICIPAL DE PORTELANDIA"
  },
  {
    "code" : "93592731000154",
    "display" : "PREFEITURA MUNICIPAL DE SALVADOR DAS MISSOES"
  },
  {
    "code" : "76407568000193",
    "display" : "PREFEITURA MUNICIPAL DE BARRA DO JACARE"
  },
  {
    "code" : "01601856000185",
    "display" : "PREFEITURA MUNICIPAL DE NOVO CABRAIS"
  },
  {
    "code" : "08244387000133",
    "display" : "GRM SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "20920625000189",
    "display" : "PREFEITURA MUNICIPAL DE TAPIRAI"
  },
  {
    "code" : "87708889000144",
    "display" : "PREFEITURA MUNICIPAL DE CONSTANTINA"
  },
  {
    "code" : "25063868000161",
    "display" : "PREFEITURA MUNICIPAL DE CARMOLANDIA"
  },
  {
    "code" : "18316182000170",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE BARRA LONGA"
  },
  {
    "code" : "46947396000180",
    "display" : "PREFEITURA MUNICIPAL DE INDIAPORA"
  },
  {
    "code" : "83024240000153",
    "display" : "PREFEITURA MUNICIPAL DE ITA"
  },
  {
    "code" : "92406289000161",
    "display" : "PREFEITURA MUNICIPAL DE LAGOAO"
  },
  {
    "code" : "04204318000145",
    "display" : "PREFEITURA MUNICIPAL DE MATO QUEIMADO"
  },
  {
    "code" : "82945718000115",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "94704061000183",
    "display" : "MUNICIPIO DE NOVA BOA VISTA"
  },
  {
    "code" : "45167517000108",
    "display" : "PREFEITURA MUNICIPAL DE REDENCAO DA SERRA"
  },
  {
    "code" : "18291369000166",
    "display" : "PREFEITURA MUNICIPAL"
  },
  {
    "code" : "18025973000140",
    "display" : "PREFEITURA MUNICIPAL DE PEDRALVA"
  },
  {
    "code" : "95990107000130",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE SUL BRASIL"
  },
  {
    "code" : "92005586000103",
    "display" : "PREFEITURA MUNICIPAL DE PINHAL"
  },
  {
    "code" : "51612828000131",
    "display" : "HOSPITAL MATERNIDADE FREI GALVAO"
  },
  {
    "code" : "92465210000173",
    "display" : "PREFEITURMA MUNICIPAL DE DR MAURICIO CARDOSO"
  },
  {
    "code" : "91105452000193",
    "display" : "MUNICIPIO DE PORTO VERA CRUZ"
  },
  {
    "code" : "89971766000127",
    "display" : "PREFEITURA MUNICIPAL DE EUGENIO DE CASTRO"
  },
  {
    "code" : "87612941000164",
    "display" : "PREFEITURA MUNICIPAL DE IRAI"
  },
  {
    "code" : "94449030000123",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE VITORIA DAS MISSOES"
  },
  {
    "code" : "84306497000160",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE JORDAO"
  },
  {
    "code" : "18132456000170",
    "display" : "PREFEITURA MUNICIPAL DE CAJURI"
  },
  {
    "code" : "45094232000194",
    "display" : "PREFEITURA MUNICIPAL DE NOVA ALIANCA"
  },
  {
    "code" : "04530895000127",
    "display" : "MUNICIPIO DE ENVIRA"
  },
  {
    "code" : "08932293000157",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PEDRA LAVRADA"
  },
  {
    "code" : "09042164000156",
    "display" : "LABORATORIO RIDIGER"
  },
  {
    "code" : "88225149000110",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE ESMERALDA RS"
  },
  {
    "code" : "25086604000123",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "11490043000119",
    "display" : "CONSORCIO PUBLICO DE SAUDE DO MACICO DE BATURITE CPSMB"
  },
  {
    "code" : "09151473000164",
    "display" : "MUNICIPIO DE CONDADO"
  },
  {
    "code" : "81144073000159",
    "display" : "LABORATORIO DE ANATOMIA PATOLOG DR HUGO DE CARVALHO LTDA SFS"
  },
  {
    "code" : "95990255000155",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E ASSISTENCIA SOCIAL"
  },
  {
    "code" : "18338228000151",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO TEIXEIRA"
  },
  {
    "code" : "05773787000148",
    "display" : "SERMA CLINICAS SERV INTEGRADOS AMBUL E DIAGNOSTICOS LTDA"
  },
  {
    "code" : "01614415000118",
    "display" : "PREFEITURA MUNICIPAL DE CORONEL DOMINGOS SOARES"
  },
  {
    "code" : "11195874000168",
    "display" : "PREFEITURA MUNICIPAL DE TACURU"
  },
  {
    "code" : "83021824000175",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01612553000168",
    "display" : "MUNICIPIO DE SOBRADO"
  },
  {
    "code" : "01612642000104",
    "display" : "PREFEITURA MUNICIPAL DE ZABELE"
  },
  {
    "code" : "95719381000170",
    "display" : "PREFEITURA DO MUNICIPIO DE QUATRO PONTES"
  },
  {
    "code" : "04216419000136",
    "display" : "PREFEITURA MUNICIPAL DE BOZANO"
  },
  {
    "code" : "01612847000190",
    "display" : "PREFEITURA MUNICIPAL DE SANTA TEREZINHA DO PROGRESSO"
  },
  {
    "code" : "07718372000288",
    "display" : "SOCIEDADE QUIXADAENSE DE PROTECAO ASSTE A MATER E INFANCIA"
  },
  {
    "code" : "50699404000193",
    "display" : "SANCET MEDICINA DIAGNOSTICA LTDA"
  },
  {
    "code" : "10513863000116",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "11214624000128",
    "display" : "UNIMED RECIFE COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "84706381000119",
    "display" : "LAR DO IDOSO BETANIA"
  },
  {
    "code" : "86897113000157",
    "display" : "CENTRO DE HEMATOLOGIA E HEMOTERAPIA DE SANTA CATARINA"
  },
  {
    "code" : "33609504000162",
    "display" : "SCMRJ SANTA CASA DA MISERICORDIA DO RIO DE JANEIRO"
  },
  {
    "code" : "02717445000112",
    "display" : "DIAGNOSE LABORATORIO DE ANATOMIA PATOLOGICA E CITOLOGIA LTDA"
  },
  {
    "code" : "24513574000121",
    "display" : "PREFEITURA MUNICIPAL DE CAMPINA GRANDE"
  },
  {
    "code" : "18239582000129",
    "display" : "PREFEITURA MUNICIPAL DE CAMPO DO MEIO"
  },
  {
    "code" : "02676031000192",
    "display" : "SMS DE FRANCISCO MACEDO"
  },
  {
    "code" : "46439113000199",
    "display" : "PREFEITURA MUNICIPAL DE SANTO EXPEDITO"
  },
  {
    "code" : "13069489000108",
    "display" : "UNIVERSIDADE ESTADUAL DO SUDOESTE DA BAHIA"
  },
  {
    "code" : "87613279000167",
    "display" : "PREFEITURA MUNICIPAL DE MAXIMILIANO DE ALMEIDA"
  },
  {
    "code" : "91987669000174",
    "display" : "PREFEITURA MUNICIPAL DE MONTE BELO DO SUL"
  },
  {
    "code" : "16457053000176",
    "display" : "ASSOC DE ASSIST E PROT A MATERNIDADE E A INFANCIA DE LAGARTO"
  },
  {
    "code" : "01299524000198",
    "display" : "CENTRO CLINICO RIACHO FUNDO LTDA"
  },
  {
    "code" : "24464109000229",
    "display" : "MINISTERIO DA EDUCACAO"
  },
  {
    "code" : "83102590000190",
    "display" : "PREFEITURA MUNICIPAL DE AGRONOMICA"
  },
  {
    "code" : "09253109000105",
    "display" : "FMS PREFEITURA MUNICIPAL DE CAMPO MOURAO"
  },
  {
    "code" : "93539161000139",
    "display" : "PREFEITURA MUNICIPAL DE PONTE PRETA"
  },
  {
    "code" : "39485412000285",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE QUEIMADOS"
  },
  {
    "code" : "37420692000137",
    "display" : "PREFEITURA MUNICIPAL DE TUPIRATINS"
  },
  {
    "code" : "25063942000140",
    "display" : "PREFEITURA MUNICIPAL DE PIRAQUE"
  },
  {
    "code" : "01067974000155",
    "display" : "PREFEITURA MUNICPAL DE PONTE ALTA DO TOCANTINS"
  },
  {
    "code" : "47355417000130",
    "display" : "LABORATORIO DE ANALISES CLINICAS DR PEDRO BONELLI SA"
  },
  {
    "code" : "02775368000157",
    "display" : "ULTRACENTER CENTRO ESP DE ULTRASSONOGRAFIA SC LTDA"
  },
  {
    "code" : "29138294000528",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PARACAMBI"
  },
  {
    "code" : "04549883000144",
    "display" : "UNIOB UNIDADE INTEGRADA DE OFTALMOLOGIA DE BRASILIA SC LTDA"
  },
  {
    "code" : "83891283000136",
    "display" : "FUNDACAO UNIVERSIDADE DO ESTADO DE SANTA CATARINA UDESC"
  },
  {
    "code" : "33543356000120",
    "display" : "ASSOCIACAO FRANCO BRASILEIRA"
  },
  {
    "code" : "24740268000128",
    "display" : "PREFEITURA MUNICIPAL DE PORTO ESTRELA"
  },
  {
    "code" : "44780609001259",
    "display" : "PREFEITURA MUNICIPAL DE BARRETOS"
  },
  {
    "code" : "80059264000150",
    "display" : "ROSARIO DO IVAI PREFEITURA MUNICIPAL"
  },
  {
    "code" : "76205699000198",
    "display" : "PREFEITURA MUNICIPAL DE SALGADO FILHO"
  },
  {
    "code" : "95685798000169",
    "display" : "MUNICIPIO DE VENTANIA"
  },
  {
    "code" : "76247360000154",
    "display" : "PREFEITURA MUNICIPAL DE XAMBRE"
  },
  {
    "code" : "75969881000152",
    "display" : "PREFEITURA MUNICIPAL DE JAPIRA"
  },
  {
    "code" : "75731018000162",
    "display" : "PREFEITURA MUNICIPAL DE ATALAIA"
  },
  {
    "code" : "75442756000190",
    "display" : "PREFEITURA MUNICIPAL DE CAMBARA"
  },
  {
    "code" : "09281376000196",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE VENTANIA"
  },
  {
    "code" : "04859833000163",
    "display" : "LABOCLINICA CENTRO DE DIAGNOSTICO LTDA"
  },
  {
    "code" : "84727601000190",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE THEOBROMA"
  },
  {
    "code" : "68753813000196",
    "display" : "LABORATORIO CENTRAL DE PINHAIS S S LTDA"
  },
  {
    "code" : "18303230000195",
    "display" : "PREFEITUA MUNICIPAL DE SERRA AZUL DE MINAS"
  },
  {
    "code" : "25043621000183",
    "display" : "PREFEITURA MUNICIPAL DE MORRO AGUDO DE GOIAS"
  },
  {
    "code" : "01613320000180",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DA PONTA"
  },
  {
    "code" : "91997056000118",
    "display" : "PREFEITURA MUNICIPAL DE SEDE NOVA"
  },
  {
    "code" : "14811848000105",
    "display" : "OAS ENGENHARIA PARTICIPACOES S A CONS MEDICO"
  },
  {
    "code" : "17888090000100",
    "display" : "PREFEITURA MUNICIPAL DE CANDEIAS"
  },
  {
    "code" : "18158261000108",
    "display" : "PREFEITURA MUNICIPAL DE DOURADOQUARA"
  },
  {
    "code" : "06554869002370",
    "display" : "MUNICIPIO DE TERESINA"
  },
  {
    "code" : "94706140000123",
    "display" : "PREFEITURA MUNICIPAL DE COLINAS"
  },
  {
    "code" : "60990751000124",
    "display" : "FUNDACAO SAO PAULO"
  },
  {
    "code" : "00766725000195",
    "display" : "PREFEITURA MUNICIPAL DE AXIXA"
  },
  {
    "code" : "76247352000108",
    "display" : "MUNICIPIO DE ALTO PIQUIRI"
  },
  {
    "code" : "11326603000102",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE LAGOA DO CARRO"
  },
  {
    "code" : "20602348000166",
    "display" : "CLINICA RADIOLOGICA SANTA BARBARA LTDA"
  },
  {
    "code" : "18188276000100",
    "display" : "PREFEIITURA MUNICIPAL DE OLIMPIO NORONHA"
  },
  {
    "code" : "95543427000142",
    "display" : "PREFEITURA DO MUNICIPIO DE PITANGUEIRAS"
  },
  {
    "code" : "75461442000134",
    "display" : "PM DE PLANALTINA DO PARANA"
  },
  {
    "code" : "11774420000141",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PEDRAO"
  },
  {
    "code" : "44494136000170",
    "display" : "PREFEITURA MUNICIPAL DE MARACAI"
  },
  {
    "code" : "10410787000113",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PETROLANDIA"
  },
  {
    "code" : "76408061000154",
    "display" : "CENTRO DE SAUDE DE JUNDIAI DO SUL"
  },
  {
    "code" : "25086596000115",
    "display" : "PREFEITURA MUNICIPAL DE BERNARDO SAYAO"
  },
  {
    "code" : "44945962000199",
    "display" : "SANTA CASA DE MISERICORDIA E ASILO DOS POBRES DE BATATAIS"
  },
  {
    "code" : "97228126000150",
    "display" : "PREFEITURA MUNICIPAL DE FORMIGUEIRO"
  },
  {
    "code" : "36901264000163",
    "display" : "FUNDACAO ESTADUAL DE INOVACAO EM SAUDE INOVA CAPIXABA"
  },
  {
    "code" : "11662191000173",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BARRA DO MENDES"
  },
  {
    "code" : "18338137000116",
    "display" : "PREFEITURA MUNICIPAL DE CHACARA"
  },
  {
    "code" : "18338145000162",
    "display" : "PREFEITURA MUNICIPAL DE CHIADOR"
  },
  {
    "code" : "13844907000189",
    "display" : "SINDICATO DOS TRABALHADORES RURAIS DE SERRINHA"
  },
  {
    "code" : "10984916000187",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SERRINHA"
  },
  {
    "code" : "00394452018657",
    "display" : "COMANDO FRONTEIRA 7 BIS RORAIMA"
  },
  {
    "code" : "03239035000176",
    "display" : "PREFEITURA MUNICIPAL DE ARAGUAIANA"
  },
  {
    "code" : "55348866000180",
    "display" : "ASSOCIACAO REGIONAL ESP DE ASSISTENCIA DA 25 REGIAO P PRUD"
  },
  {
    "code" : "03507415002007",
    "display" : "SECRETARIA DE JUSTICA E SEGURANCA PUBLICA DO ESTADO DE MT"
  },
  {
    "code" : "16257719000142",
    "display" : "PREFEITURA MUNICIPAL DE CATURAMA"
  },
  {
    "code" : "61720967000132",
    "display" : "SAE SERVICOS DE ANALISES ESPECIALIZADAS LTDA"
  },
  {
    "code" : "82926536000105",
    "display" : "PREFEITURA MUNICIPAL DE SAO LUDGERO"
  },
  {
    "code" : "04407462000189",
    "display" : "LABORATORIO DE ANALISES CLINICAS CORDEIRO SOUZA LTDA"
  },
  {
    "code" : "87613451000182",
    "display" : "PREFEITURA MUNICIPAL DE BARAO DE COTEGIPE"
  },
  {
    "code" : "72446578000187",
    "display" : "LABORATORIO DE ANALISES CLINICAS BERNARDI SS LTDA"
  },
  {
    "code" : "17878554000199",
    "display" : "FUNDACAO DE ENSINO E TECNOLOGIA DE ALFENAS"
  },
  {
    "code" : "17747965000145",
    "display" : "PREFEITURA MUNICIPAL DE PAIVA"
  },
  {
    "code" : "75845529000105",
    "display" : "PREFEITURA MUNICIPAL DE MIRASELVA"
  },
  {
    "code" : "01767342000102",
    "display" : "PREFEITURA MUNICIPAL DE JAUPACI"
  },
  {
    "code" : "02639174000124",
    "display" : "SMS DE SANTANA DO PIAUI"
  },
  {
    "code" : "84714682000194",
    "display" : "FUNDACAO EDUCACIONAL DA REGIAO DE JOINVILLE FURJ"
  },
  {
    "code" : "76950088000174",
    "display" : "FUNDO MUNICIPAL DE SAUDE IRETAMA"
  },
  {
    "code" : "09502448000188",
    "display" : "PREFEITURA MUNICIPAL DE SANTA LUCIA"
  },
  {
    "code" : "82951245001564",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "02106664000165",
    "display" : "ORGANIZACAO DAS VOLUNTARIAS DE GOIAS"
  },
  {
    "code" : "45094901000128",
    "display" : "PREFEITURA MUNICIPAL DE POTIRENDABA"
  },
  {
    "code" : "02364226000105",
    "display" : "ASSOCIACAO BENEFICENTE MARCOS DONADON"
  },
  {
    "code" : "76950047000188",
    "display" : "PREFEITURA MUNICIPAL DE QUINTA DO SOL"
  },
  {
    "code" : "08258295000102",
    "display" : "FUNDACAO UNIVERSIDADE DO ESTADO DO RIO GRANDE DO NORTE"
  },
  {
    "code" : "17734906000213",
    "display" : "PREFEITURA MUNICIPAL DE PALMA"
  },
  {
    "code" : "60453024000128",
    "display" : "ASSOCIACAO DO SANATORIO SIRIO HOSPITAL DO CORACAO"
  },
  {
    "code" : "58144437000189",
    "display" : "SLAB SERVICOS LABORATORIAIS SC LTDA"
  },
  {
    "code" : "75741348000139",
    "display" : "PREFEITURA MUNICIPAL"
  },
  {
    "code" : "18298190000130",
    "display" : "PREFEITURA MUNICIPAL DE CAMPOS ALTOS"
  },
  {
    "code" : "05182233000176",
    "display" : "PREFEITURA MUNICIPAL DE SANTAREM"
  },
  {
    "code" : "87613469000184",
    "display" : "PREFEITURA MUNICIPAL DE ARATIBA"
  },
  {
    "code" : "59764399000120",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO ARACANGUA"
  },
  {
    "code" : "08080210000149",
    "display" : "PREFEITURA MUNICIPAL DE SAO TOME"
  },
  {
    "code" : "00284077000130",
    "display" : "SISTEMA INTEGRADO DE ATENDIMENTO AO TRAUMA EM EMERGENCIA"
  },
  {
    "code" : "76208842000103",
    "display" : "PREFEITURA MUNICIPAL DE CATANDUVAS"
  },
  {
    "code" : "16137291000102",
    "display" : "MUNICIPIO DE AURELINO LEAL"
  },
  {
    "code" : "01612598000132",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "08546934000135",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SENHOR DO BONFIM"
  },
  {
    "code" : "94707486000146",
    "display" : "ESTRATEGIA DE SAUDE DA FAMILIA DE LINDOLFO COLLOR"
  },
  {
    "code" : "06263881000110",
    "display" : "CLINICA DE PSICOLOGIA E ANALISE DO COMPORTAMENTO ROBERTA POH"
  },
  {
    "code" : "94444189000155",
    "display" : "PREFEITURA MUNICIPAL DE VILA NOVA DO SUL"
  },
  {
    "code" : "18334300000172",
    "display" : "FARMACIA DE MINAS"
  },
  {
    "code" : "80913031000172",
    "display" : "MUNICIPIO DE OURO VERDE"
  },
  {
    "code" : "44563583000134",
    "display" : "CAPS I IPAUSSU"
  },
  {
    "code" : "04515553000138",
    "display" : "OFTALMOLOGIA OTORRINOLARINGOLOGIA MEDICI DE GRUPO ESPEC LTDA"
  },
  {
    "code" : "11049798000182",
    "display" : "PREFEITURA MUNICIPAL DE CHA DE ALEGRIA"
  },
  {
    "code" : "65711699000143",
    "display" : "PREFEITURA MUNICIPAL DE NOVAIS"
  },
  {
    "code" : "02758526000160",
    "display" : "CLINICA SANTA MARTA LTDA"
  },
  {
    "code" : "18242800000184",
    "display" : "MUNICIPIO DE CARVALHOPOLIS"
  },
  {
    "code" : "18715516000188",
    "display" : "MINAS GERAIS SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "01612395000146",
    "display" : "MUNICIPIO DE ITAJA"
  },
  {
    "code" : "92411974000186",
    "display" : "MUNICIPIO DE NICOLAU VERGUEIRO"
  },
  {
    "code" : "01613395000160",
    "display" : "FARMACIA DE MINAS UNIDADE DE SANTA HELENA DE MINAS"
  },
  {
    "code" : "80623606000112",
    "display" : "MUNICIPIO DE IRACEMINHA"
  },
  {
    "code" : "12227351000119",
    "display" : "MUNICIPIO DE ANADIA"
  },
  {
    "code" : "01612599000187",
    "display" : "MUNICIPIO DE NOVA SANTA RITA"
  },
  {
    "code" : "87613659000100",
    "display" : "PREFEITURA MUNICIPAL DE PORTO LUCENA"
  },
  {
    "code" : "01612805000159",
    "display" : "MUNICIPIO DE SEBASTIAO BARROS"
  },
  {
    "code" : "02649559000172",
    "display" : "SMS DE MARCOLANDIA"
  },
  {
    "code" : "13108899000102",
    "display" : "MUNICIPIO DE GENERAL MAYNARD"
  },
  {
    "code" : "01787236000182",
    "display" : "POSTO DE SAUDE ARVOREDO"
  },
  {
    "code" : "45126992000136",
    "display" : "PREFEITURA MUNICIPAL DE PALMARES PAULISTA"
  },
  {
    "code" : "76205657000157",
    "display" : "PREFEITURA MUNICIPAL DE ENEAS MARQUES"
  },
  {
    "code" : "06553887000393",
    "display" : "PREFEITURA MUNICIPAL DE PIRACURUCA"
  },
  {
    "code" : "76208834000159",
    "display" : "MUNICIPIO DE CAPITAO LEONIDAS MARQUES"
  },
  {
    "code" : "07566384000153",
    "display" : "BACELLAR LABORATORIOS LTDA"
  },
  {
    "code" : "18401018000160",
    "display" : "UNIDADE BASICA DE SAUDE DOUTOR JEFERSON BATALHA VARGAS"
  },
  {
    "code" : "25141292000103",
    "display" : "PREFEITURA MUNICIPAL DE AGUA FRIA DE GOIAS"
  },
  {
    "code" : "07158578000110",
    "display" : "ACADEMIA DA SAUDE DONA CIDOCA"
  },
  {
    "code" : "41343187000103",
    "display" : "FUNDACAO OTILIA CORREIA SARAIVA"
  },
  {
    "code" : "18132464000117",
    "display" : "PREFEITURA MUNICIPAL DE COIMBRA"
  },
  {
    "code" : "01616837000122",
    "display" : "PREFEITURA MUNICIPAL DE ROSARIO DA LIMEIRA"
  },
  {
    "code" : "07720960000175",
    "display" : "FUNDO MUNICIPAL DE SAUDE ALTO PARAISO DE GOIAS"
  },
  {
    "code" : "02449672000104",
    "display" : "SMS PASSAGEM FANCA DO PIAUI"
  },
  {
    "code" : "27167402000212",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO CALCADO"
  },
  {
    "code" : "92518737000119",
    "display" : "TRIBUNAL REGIONAL FEDERAL DA 4 REGIAO"
  },
  {
    "code" : "82815085000120",
    "display" : "CENTRAL DE REGULACAO MUNICIPAL AMBULATORIAL DE PERITIBA"
  },
  {
    "code" : "76002666000140",
    "display" : "VIGILANCIA EM SAUDE DE PIEN"
  },
  {
    "code" : "75771279000106",
    "display" : "MUNICIPIO DE CALIFORNIA"
  },
  {
    "code" : "93021632009330",
    "display" : "SECRETARIA DE AGRICULTURA PECUARIA E DESENVOLVIMENTO RURAL"
  },
  {
    "code" : "78493343000122",
    "display" : "FUNDO MUNICIPAL DE SAUDE CELSO RAMOS"
  },
  {
    "code" : "46362927000172",
    "display" : "PREFEITURA MUNICIPAL DE BROTAS"
  },
  {
    "code" : "27080530001204",
    "display" : "ESTADO DO ESPIRITO SANTO"
  },
  {
    "code" : "13808217000174",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13639475000174",
    "display" : "SUPERINTENDENCIA GERAL DE ADMINISTRACAO PENITENCIARIA"
  },
  {
    "code" : "04213529000144",
    "display" : "POLO ACADEMIA DE SAUDE"
  },
  {
    "code" : "13718671000134",
    "display" : "MUNICIPIO DE IBIQUERA"
  },
  {
    "code" : "08079915000146",
    "display" : "PREFEITURA MUNICIPAL DE SAO PEDRO"
  },
  {
    "code" : "01612318000196",
    "display" : "MUNICIPIO DE BREJO DE AREIA"
  },
  {
    "code" : "18409235000105",
    "display" : "MUNICIPIO DE SAO JOSE DA SAFIRA"
  },
  {
    "code" : "46935110000146",
    "display" : "MUNICIPIO DE MENDONCA"
  },
  {
    "code" : "13720263000117",
    "display" : "MUNICIPIO DE MILAGRES"
  },
  {
    "code" : "07711963000142",
    "display" : "PREFEITURA MUNICIPAL DE PARAMOTI"
  },
  {
    "code" : "17217985000104",
    "display" : "UNIVERSIDADE FEDERAL DE MINAS GERAIS"
  },
  {
    "code" : "01612677000143",
    "display" : "MUNICIPIO DE JOCA MARQUES"
  },
  {
    "code" : "07520141000184",
    "display" : "PREF M IPAUMIRIM"
  },
  {
    "code" : "02524202000168",
    "display" : "CARDIOVASCULAR SOCIEDADE SIMPLES LTDA"
  },
  {
    "code" : "82892332000192",
    "display" : "UNIDADE SANITARIA DE ANITAPOLIS"
  },
  {
    "code" : "44935278000126",
    "display" : "PREFEITURA MUNICIPAL DE RANCHARIA"
  },
  {
    "code" : "13075262000167",
    "display" : "LABOHEFLABORATORIO CLINICO DE SERGIPE"
  },
  {
    "code" : "32479123000143",
    "display" : "UNIVERSIDADE FEDERAL DO ESPIRITO SANTO"
  },
  {
    "code" : "10758411000102",
    "display" : "SEC MUN DE SAUDE DE SAO FRANCISCO DO PIAUI"
  },
  {
    "code" : "08354383000108",
    "display" : "MUNICIPIO DE MONTANHAS"
  },
  {
    "code" : "16434441000131",
    "display" : "MUNICIPIO DE LAGEDO DO TABOCAL"
  },
  {
    "code" : "87613428000198",
    "display" : "PREFEITURA MUNICIPAL DE GAURAMA"
  },
  {
    "code" : "92411875000102",
    "display" : "PREFEITURA MUNICIPAL DE GENTIL"
  },
  {
    "code" : "45135944000104",
    "display" : "PREFEITURA MUNICIPAL DE SANTA CLARA D OESTE"
  },
  {
    "code" : "45138088000140",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DA PONTE PENSA"
  },
  {
    "code" : "01611211000123",
    "display" : "PREFEITURA MUNICIPAL DE SANTA SALETE"
  },
  {
    "code" : "45116712000109",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DAS DUAS PONTES"
  },
  {
    "code" : "00394544004687",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "01621539000120",
    "display" : "MUNICIPIO DE BERNARDINO BATISTA"
  },
  {
    "code" : "04996269000120",
    "display" : "CELIA APARECIDA MANGINI CIA LTDA"
  },
  {
    "code" : "10427619000130",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE IBIMIRIM PE"
  },
  {
    "code" : "00131344000130",
    "display" : "GOB GRUPO DE ORTOTRAUMATOLOGIA DA BAHIA S C LTDA"
  },
  {
    "code" : "15307010000141",
    "display" : "ANATOMO PATOLOGISTAS ASSOCIADOS S S LTDA"
  },
  {
    "code" : "04217901000190",
    "display" : "PREFEITURA MUNICIPAL DE JACUIZINHO"
  },
  {
    "code" : "01621714000180",
    "display" : "PREFEITURA MUNICIPAL DE MUITOS CAPOES"
  },
  {
    "code" : "98416225000128",
    "display" : "FISIOTERAPIA REUNIDAS LTDA"
  },
  {
    "code" : "92000207000184",
    "display" : "ACADEMIA DE SAUDE PARAISO DO SUL"
  },
  {
    "code" : "44919314000168",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO PAU DALHO"
  },
  {
    "code" : "37421039000192",
    "display" : "PREFEITURA MUNICIPAL DE SANTA MARIA DO TOCANTINS"
  },
  {
    "code" : "01613765000160",
    "display" : "MUNICIPIO DE CARAMBEI"
  },
  {
    "code" : "82939463000188",
    "display" : "MUNICIPIO DE JABORA"
  },
  {
    "code" : "96291141016779",
    "display" : "SAO PAULO SECRETARIA DA ADMINISTRACAO PENITENCIARIA"
  },
  {
    "code" : "06554828000178",
    "display" : "PREFEITURA MUNICIPAL DE SAO GONCALO DO PIAUI"
  },
  {
    "code" : "27174127000183",
    "display" : "PREFEITURA MUNICIPAL DE DIVINO DE SAO LOURENCO"
  },
  {
    "code" : "96291141007869",
    "display" : "SECRETARIA DE ADMINISTRACAO PENITENCIARIA"
  },
  {
    "code" : "01619207000101",
    "display" : "UNIDADE BASICA DE SAUDE DE CANAS"
  },
  {
    "code" : "92453802000175",
    "display" : "PREFEITURA MUNICIPAL DE AUREA"
  },
  {
    "code" : "00394429020993",
    "display" : "COMANDO DA AERONAUTICA"
  },
  {
    "code" : "75845537000151",
    "display" : "PREFEITURA MUNICIPAL DE GUARACI"
  },
  {
    "code" : "25064072000123",
    "display" : "PREFEITURA MUNICIPAL DE DARCINOPOLIS"
  },
  {
    "code" : "07172665000121",
    "display" : "SECRETARIA DE ESTADO DE JUSTICA SEJUS"
  },
  {
    "code" : "92457175000140",
    "display" : "PREFEITURA MUNICIPAL DE IVORA"
  },
  {
    "code" : "67160507000183",
    "display" : "PREFEITURA DO MUNICIPIO DE VARGEM"
  },
  {
    "code" : "76970367000108",
    "display" : "ACADEMIA DA SAUDE"
  },
  {
    "code" : "13108733000196",
    "display" : "PREFEITURA MUNICIPAL DE DIVINA PASTORA"
  },
  {
    "code" : "01067149000150",
    "display" : "PREFEITURA MUNICIPAL DE CONCEICAO DO TO"
  },
  {
    "code" : "03406841000191",
    "display" : "CENTRO INTEGRADO DE DIAGNOSTICO LTDA"
  },
  {
    "code" : "82558149000155",
    "display" : "CENTRAL DE REGULACAO"
  },
  {
    "code" : "18602052000101",
    "display" : "PREF MUN DE GUIMARANIA"
  },
  {
    "code" : "18307389000188",
    "display" : "MUNICIPIO DE BRAUNAS"
  },
  {
    "code" : "66831959000187",
    "display" : "MUNICIPIO DE SALTINHO"
  },
  {
    "code" : "13870794000196",
    "display" : "LAIS BRUNOZI AVELAR"
  },
  {
    "code" : "46502423000100",
    "display" : "NASA LABORATORIO BIOCLINICO LTDA"
  },
  {
    "code" : "92465228000175",
    "display" : "MUNICIPIO DE ALEGRIA"
  },
  {
    "code" : "26989350000701",
    "display" : "FUNDACAO NACIONAL DE SAUDE"
  },
  {
    "code" : "82826462000127",
    "display" : "MUNICIPIO DE ARROIO TRINTA"
  },
  {
    "code" : "01605306000134",
    "display" : "MUNICIPIO DE ITAARA"
  },
  {
    "code" : "95990115000187",
    "display" : "MUNICIPIO DE NOVO HORIZONTE"
  },
  {
    "code" : "03910210000105",
    "display" : "SERVICO SOCIAL DA INDUSTRIA"
  },
  {
    "code" : "06124739000191",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE VARGAS"
  },
  {
    "code" : "02703617000107",
    "display" : "SMS DE CAMPINAS DO PIAUI"
  },
  {
    "code" : "45162864000148",
    "display" : "PREFEITURA MUNICIPAL DE RIOLANDIA"
  },
  {
    "code" : "92455393000146",
    "display" : "PREFEITURA MUNICIPAL DE NOVA ESPERANCA DO SUL"
  },
  {
    "code" : "33004540000100",
    "display" : "FUNDACAO UNIVERSIDADE FEDERAL DE MATO GROSSO"
  },
  {
    "code" : "01289973000155",
    "display" : "CONSORCIO INTERMUNICIPAL MULTIFINALITARIO ALTO MEDIO SAO FRA"
  },
  {
    "code" : "30417208000171",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ITALVA"
  },
  {
    "code" : "01612830000132",
    "display" : "MUNICIPIO DE SANTANA DO MARANHAO"
  },
  {
    "code" : "01785492000130",
    "display" : "POLO DA ACADEMIA DA SAUDE"
  },
  {
    "code" : "88187935000170",
    "display" : "PREFEITURA MUNICIPAL DE ROCA SALES"
  },
  {
    "code" : "59767921000127",
    "display" : "MUNICIPIO DE LOURDES"
  },
  {
    "code" : "18178962000109",
    "display" : "MUNICIPIO DE IBITIURA DE MINAS"
  },
  {
    "code" : "01303619000138",
    "display" : "PREFEITURA MUNICIPAL DE NOVA AURORA"
  },
  {
    "code" : "01795931000196",
    "display" : "SMS DE ALAGOIHA DO PIAUI"
  },
  {
    "code" : "10360293000171",
    "display" : "HOSPITAL MILITAR DE AREA DE PORTO ALEGRE"
  },
  {
    "code" : "44555688000141",
    "display" : "MUNICIPIO DE PRESIDENTE ALVES"
  },
  {
    "code" : "93539153000192",
    "display" : "MUNICIPIO DE BARRA DO RIO AZUL"
  },
  {
    "code" : "24851495000120",
    "display" : "PREFEITURA MUNICIPAL DE NOVA ROSALANDIA"
  },
  {
    "code" : "28606630004978",
    "display" : "MUNICIPIO DE NOVA FRIBURGO"
  },
  {
    "code" : "13583637000108",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MARAPANIM"
  },
  {
    "code" : "01997044000109",
    "display" : "CARDIMAGEM CENTRO DE DIAGNOSTICO S S LTDA"
  },
  {
    "code" : "78279981000145",
    "display" : "MUNICIPIO DE CANTAGALO"
  },
  {
    "code" : "46231882000105",
    "display" : "MUNICIPIO DE UBIRAJARA"
  },
  {
    "code" : "75972760000160",
    "display" : "MUNICIPIO DE CAPANEMA"
  },
  {
    "code" : "33781055002189",
    "display" : "FUNDACAO OSWALDO CRUZ"
  },
  {
    "code" : "04314624000134",
    "display" : "SMS PAU DARCO"
  },
  {
    "code" : "91693283000150",
    "display" : "ACADEMIA DE SAUDE"
  },
  {
    "code" : "13937149000143",
    "display" : "BAHIA SECRETARIA DA SEGURANCA PUBLICA"
  },
  {
    "code" : "01615883000107",
    "display" : "PREFEITURA MUNICIPAL DE PUGMIL"
  },
  {
    "code" : "37464989000102",
    "display" : "PREFEITURA MUNICIPAL DE NOVA MARILANDIA"
  },
  {
    "code" : "85516482000190",
    "display" : "FARMACIA E DROGARIA CAMPOBRAS LTDA"
  },
  {
    "code" : "02108023000140",
    "display" : "CESED CENTRO DE ENSINO SUPERIOR E DESENVOLVIMENTO LTDA"
  },
  {
    "code" : "45318581000142",
    "display" : "PREFEITURA MUNICIPAL DE RESTINGA"
  },
  {
    "code" : "75924290000169",
    "display" : "PROGRAMA ACADEMIA DA SAUDE"
  },
  {
    "code" : "18194217000145",
    "display" : "MUNICIPIO DE CARVALHOS"
  },
  {
    "code" : "12361267000193",
    "display" : "HAPVIDA ASSISTENCIA MEDICA S A"
  },
  {
    "code" : "87612883000179",
    "display" : "MUNICIPIO DE VICENTE DUTRA"
  },
  {
    "code" : "08096083000176",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO SERIDO"
  },
  {
    "code" : "91553966000101",
    "display" : "PREFEITURA MUNICIPAL DE DEZESSEIS DE NOVEMBRO"
  },
  {
    "code" : "92962869000135",
    "display" : "ASSOCIACAO DE LITERATURA E BENEFICENCIA"
  },
  {
    "code" : "18133926000110",
    "display" : "PREFEITURA MUNICIPAL DE SAO MIGUEL DO ANTA"
  },
  {
    "code" : "75378844000170",
    "display" : "MUNICIPIO DE GUAPOREMA"
  },
  {
    "code" : "83027045000187",
    "display" : "MUNICIPIO DE GUARUJA DO SUL"
  },
  {
    "code" : "25452301000187",
    "display" : "SOCIEDADE EDUCACIONAL UBERABENSE"
  },
  {
    "code" : "76767219000182",
    "display" : "UNIMED REGIONAL MARINGA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "03530863000169",
    "display" : "COMPLEXO PRISIONAL DE APARECIDA DE GOIANIA"
  },
  {
    "code" : "11283607000142",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "29204567000161",
    "display" : "LABORATORIO ALCANTARA LTDA"
  },
  {
    "code" : "04214704000118",
    "display" : "PREFEITURA MUNICIPAL DE NOVA SANTA HELENA"
  },
  {
    "code" : "18175289000145",
    "display" : "FB ODONTOLOGIA"
  },
  {
    "code" : "02231696000192",
    "display" : "CENTRO DE ESPECIALIDADES ODONTOLOGICAS REGIONAL CISA"
  },
  {
    "code" : "87613352000109",
    "display" : "PREFEITURA MUNICIPAL DE VIADUTOS"
  },
  {
    "code" : "10455823000165",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CONCORDIA SC"
  },
  {
    "code" : "03246641000119",
    "display" : "FUNDACAO MARIA CARVALHO SANTOS"
  },
  {
    "code" : "08176213000180",
    "display" : "CLINICARDIO SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "37313475000148",
    "display" : "UNIMED DE PALMAS TO COOPERATIVA DE TRABALHO MEDICO LTDA"
  },
  {
    "code" : "94706132000187",
    "display" : "MUNICIPIO DE CAPITAO"
  },
  {
    "code" : "59851600000106",
    "display" : "ESF JARDIM PRIMAVERA"
  },
  {
    "code" : "05858247000167",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BOM JESUS"
  },
  {
    "code" : "08084691000160",
    "display" : "PREFEITURA MUNICIPAL DE PARAU"
  },
  {
    "code" : "11450042000140",
    "display" : "ODONTO ARTE CLINICA ODONTOLOGICA LTDA"
  },
  {
    "code" : "46162178000130",
    "display" : "PREFEITURA MUNICIPAL DE BARBOSA"
  },
  {
    "code" : "45374261000100",
    "display" : "PREFEITURA MUNICIPAL DE CANDIDO RODRIGUES"
  },
  {
    "code" : "89914766000195",
    "display" : "INSTITUTO ROENTGEN DE RADIODIAGNOSTICO S S LTDA"
  },
  {
    "code" : "02135477000100",
    "display" : "DIAGNOSTIOCOS POR IMAGEM PRESECOR SC LTDA"
  },
  {
    "code" : "87613063000100",
    "display" : "PREFEITURA MUNICIPAL DE CATUIPE"
  },
  {
    "code" : "80234826000154",
    "display" : "ASSOCIACAO MISSIONARIA DE BENEFICENCIA DAS IRMAS SERVAS DO E"
  },
  {
    "code" : "73966913000130",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE CENTRO REG ESPECIALIDADES"
  },
  {
    "code" : "27031566000137",
    "display" : "MARCOS DANIEL LABORATORIO LTDA"
  },
  {
    "code" : "25107517000105",
    "display" : "PREFEITURA MUNICIPAL DE SANTA FE DE GOIAS"
  },
  {
    "code" : "44470300000100",
    "display" : "PREFEITURA MUNICIPAL DE ECHAPORA"
  },
  {
    "code" : "51105138000196",
    "display" : "ASSOCIACAO DOS FORNECEDORES DE CANA DA ALTA NOROESTE AFCANA"
  },
  {
    "code" : "01990521000104",
    "display" : "CONSORCIO INTERMUN SAUDE MUNICIP MICRO REGIAO ALTO RIO PARDO"
  },
  {
    "code" : "33457634000127",
    "display" : "POLICIA MILITAR DA BAHIA"
  },
  {
    "code" : "61821344000156",
    "display" : "INSTITUTO BUTANTAN"
  },
  {
    "code" : "87263364000142",
    "display" : "CONG IRMAS SERVAS IMACULADA CONC VIRGEM MARIA"
  },
  {
    "code" : "44528842000196",
    "display" : "PREFEITURA MUNICIPAL DE GETULINA"
  },
  {
    "code" : "04631722000103",
    "display" : "MEDICINA NUCLEAR 9 DE JULHO LTDA"
  },
  {
    "code" : "46020301000188",
    "display" : "SOCIEDADE CAMPINEIRA DE EDUCACAO E INSTRUCAO"
  },
  {
    "code" : "44556207000112",
    "display" : "PREFEITURA MUNICIPAL DE URU"
  },
  {
    "code" : "92399153000171",
    "display" : "HOSPITAL MUNICIPAL SALDANHA MARINHO"
  },
  {
    "code" : "42272492000114",
    "display" : "POLICLINICA ITUBERA LTDA"
  },
  {
    "code" : "00249878000165",
    "display" : "MEDILABS SA"
  },
  {
    "code" : "04280196000176",
    "display" : "UNIVERSIDADE DO ESTADO DO AMAZONAS"
  },
  {
    "code" : "15102288036373",
    "display" : "AMBULATORIO PATRONAL DE SAUDE OCUPACIONAL"
  },
  {
    "code" : "16255523000119",
    "display" : "HOSPITAL NOSSA SENHORA DA SAUDE"
  },
  {
    "code" : "09555379000170",
    "display" : "ACLIMED CLINICA MEDICA LTDA"
  },
  {
    "code" : "13064113000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BETIM"
  },
  {
    "code" : "09206510000194",
    "display" : "FUNDO MUNICPAL DE SAUDE DE PARACAMBI"
  },
  {
    "code" : "01616680000135",
    "display" : "MUNICIPIO DE SAO FRANCISCO DO BREJAO HOSPITAL SANTA ROSA"
  },
  {
    "code" : "12284122000136",
    "display" : "PREFEITURA MUNICIPAL DE DIAS DAVILA"
  },
  {
    "code" : "06157948000131",
    "display" : "HARPA SERVICOS MEDICOS E DIAGNOSTICOS LTDA"
  },
  {
    "code" : "46211694000107",
    "display" : "PREFEITURA MUNICIPAL DE IBIRAREMA"
  },
  {
    "code" : "46211686000160",
    "display" : "PREFEITURA MUNICIPAL DE SALTO GRANDE"
  },
  {
    "code" : "56577059000100",
    "display" : "HOSPITAL DAS CLINICAS FMUSPFUNDACAO FACULDADE DE MEDICINA"
  },
  {
    "code" : "86185220000152",
    "display" : "ASSOCIACAO DAS IRMAS FRANCISCANAS DE SAO JOSE"
  },
  {
    "code" : "45134236000159",
    "display" : "PREFEITURA MUNICIPAL DE PARANAPUA"
  },
  {
    "code" : "03804327000104",
    "display" : "SERVICO SOCIAL DA INDUSTRIA SESI"
  },
  {
    "code" : "76206481000158",
    "display" : "MUNICIPIO DE MEDIANEIRA"
  },
  {
    "code" : "82777244000140",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE CASTELLO BRANCO"
  },
  {
    "code" : "28947885000150",
    "display" : "ASSOCIACAO FLUMINENSE DE ASSIST A MULHER CRIANCA E AO IDOSO"
  },
  {
    "code" : "05920719000164",
    "display" : "CENTRO ODONTOLOGICO PORTO DO CAMPINHO LTDA"
  },
  {
    "code" : "01613428000172",
    "display" : "PREFEITURA MUNICIPAL DE LUZERNA"
  },
  {
    "code" : "06553697000104",
    "display" : "PM CONCEICAO DO CANINDE"
  },
  {
    "code" : "09720272000130",
    "display" : "CLINICA MAIA LTDA"
  },
  {
    "code" : "88859962000141",
    "display" : "PREFEITURA MUNICIPAL DE PEDRO OSORIO"
  },
  {
    "code" : "87612909000189",
    "display" : "MUNICIPIO DE PALMITINHO"
  },
  {
    "code" : "44926723000191",
    "display" : "PREFEITURA MUNICIPAL DE IRAPURU"
  },
  {
    "code" : "18315218000109",
    "display" : "MUNICIPIO DE LEANDRO FERREIRA"
  },
  {
    "code" : "09105181000195",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE FORMOSA"
  },
  {
    "code" : "11329685000130",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE TRINDADE"
  },
  {
    "code" : "33789967000153",
    "display" : "APAE DE SAO GABRIEL DO OESTE"
  },
  {
    "code" : "05356956000144",
    "display" : "RADIOTEC SERVICOS LTDA"
  },
  {
    "code" : "00941770000139",
    "display" : "CLINICA DE OTORRINOS ABREU RIMI REIS S C LTDA"
  },
  {
    "code" : "76652122000124",
    "display" : "LABORAN ANALISES CLINICAS"
  },
  {
    "code" : "10787852000124",
    "display" : "VIDACLIN CLINICA MEDICA LTDA"
  },
  {
    "code" : "01591618000136",
    "display" : "PREFEITURA MUNICIPAL DE PORTO BARREIRO"
  },
  {
    "code" : "10572872000188",
    "display" : "LABORATORIO AMARAL LTDA"
  },
  {
    "code" : "18712166000104",
    "display" : "PREFEITURA MUNICIPAL DE CORDISLANDIA FARMACIA DE MINAS"
  },
  {
    "code" : "01612552000113",
    "display" : "SMS SECRETARIA MUNICIPAL DE SAUDE MARQUINHO"
  },
  {
    "code" : "01612453000131",
    "display" : "ARIRANHA DO IVAI PREFEITURA MUNICIPAL"
  },
  {
    "code" : "95680831000168",
    "display" : "PREFEITURA DO MUNICIPIO DE LIDIANOPOLIS"
  },
  {
    "code" : "14798452000175",
    "display" : "MINARI E PALOTTA ANALISES CLINICAS LTDA ME"
  },
  {
    "code" : "27578434001525",
    "display" : "UNIMED VITORIA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "50529502000263",
    "display" : "CEAM CENTRO DE ASSISTENCIA MEDICA MORATO S S LTDA"
  },
  {
    "code" : "06931131000179",
    "display" : "MEDCON CENTER LTDA"
  },
  {
    "code" : "08428765000139",
    "display" : "LIGA NORTE RIOGRANDENSE CONTRA O CANCER"
  },
  {
    "code" : "03388742000124",
    "display" : "FLIC COMERCIO DE APARELHOS AUDITIVOS LTDA ME"
  },
  {
    "code" : "07309266000160",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE"
  },
  {
    "code" : "89891337000140",
    "display" : "HOSPITAL DE CARIDADE SAO ROQUE"
  },
  {
    "code" : "08257417000146",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PORTO SEGURO SMS"
  },
  {
    "code" : "04172259000170",
    "display" : "BIO SCAN DIAGNOSTICO POR IMAGEM LTDA"
  },
  {
    "code" : "01944247000129",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PEDRO LAURENTINO"
  },
  {
    "code" : "01135409000188",
    "display" : "PREFEITURA MUNICIPAL DE NOVA AMERICA"
  },
  {
    "code" : "25063983000136",
    "display" : "PREFEITURA MUNICIPAL DE SAO BENTO"
  },
  {
    "code" : "02319394000170",
    "display" : "MUNICIPIO DE LAGOA FORMOSA"
  },
  {
    "code" : "23931208000120",
    "display" : "INST RIOGRANDENSE DE DES SOCIAL INTEG DE SALDANHO MARINHO"
  },
  {
    "code" : "03847920000138",
    "display" : "PASTORAL DE AUXILIO COMUNITARIO AO TOXICOMANO PACTO SS"
  },
  {
    "code" : "44430221000175",
    "display" : "PREFEITURA MUNICIPAL DE MURUTINGA DO SUL"
  },
  {
    "code" : "02669976000187",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13112289000182",
    "display" : "PREFEITURA MUNICIPAL DE CUMBE"
  },
  {
    "code" : "18128272000137",
    "display" : "PREFEITURA MUNICIPAL DE BRAS PIRES"
  },
  {
    "code" : "46643482000107",
    "display" : "PREFEITURA MUNICIPAL DE SAUDE DE MONTEIRO LOBATO"
  },
  {
    "code" : "44437549000113",
    "display" : "PREFEITURA MUNICIPAL DE RUBIACEA"
  },
  {
    "code" : "12022576000139",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CONCEICAO DA FEIRA"
  },
  {
    "code" : "04158995000174",
    "display" : "PREFEITURA MUNICIPAL DE ITATI"
  },
  {
    "code" : "60840055000131",
    "display" : "FLEURY SA"
  },
  {
    "code" : "08169278000107",
    "display" : "PREFEITURA MUNICIPAL DE VILA FLOR"
  },
  {
    "code" : "27578434000120",
    "display" : "UNIMED VITORIA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "00995538000183",
    "display" : "CISMEV CONSORCIO INTERMU DE SAUDE DO M RIO DAS VELHAS"
  },
  {
    "code" : "35855626000164",
    "display" : "CELULA CENTRO DE DIAGNOSTICOS ESPECIALIZADOS LTDA"
  },
  {
    "code" : "37622149000112",
    "display" : "MUNICIPIO DE CALDAZINHA"
  },
  {
    "code" : "63025530000538",
    "display" : "UNIVERSIDADE DE SAO PAULO"
  },
  {
    "code" : "32412819000152",
    "display" : "MUNICIPIO DE VASSOURAS"
  },
  {
    "code" : "13233036000167",
    "display" : "MUNICIPIO DE GAVIAO"
  },
  {
    "code" : "03851171000112",
    "display" : "SERVICO SOCIAL DA INDUSTRIA"
  },
  {
    "code" : "61699567000192",
    "display" : "SPDM ASSOCIACAO PAULISTA PARA O DESENVOLVIMENTO DA MEDICINA"
  },
  {
    "code" : "12987708000167",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE BREJO SANTO"
  },
  {
    "code" : "25064056000130",
    "display" : "PREFEITURA MUNICIPAL DE PALMEIRAS DO TOCANTINS"
  },
  {
    "code" : "18836973000120",
    "display" : "PREFEITURA MUNICIPAL DE SANTO ANTONIO DO GRAMA"
  },
  {
    "code" : "45735461000140",
    "display" : "MUNICIIPIO DE ITOBI"
  },
  {
    "code" : "31082204000495",
    "display" : "CASA DE SAUDE SANTA MARIA S A EM RECUPERACAO JUDICIAL"
  },
  {
    "code" : "03004504000178",
    "display" : "MISSAO CRISTA BRASILEIRA"
  },
  {
    "code" : "09303602000192",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BARBOSA FERRAZ"
  },
  {
    "code" : "13937170000149",
    "display" : "FUNDO MUNICIPA LDE SAUDE DE EQUADOR RN"
  },
  {
    "code" : "45116290000171",
    "display" : "PREFEITURA MUNICIPAL DE MIRA ESTRELA"
  },
  {
    "code" : "95780441000160",
    "display" : "PREFEITURA MUNICIPAL DE CAPIVAR DE BAIXO"
  },
  {
    "code" : "24856569000111",
    "display" : "PREFEITURA MUNICIPAL DE BUTINOPOLIS"
  },
  {
    "code" : "02987880000167",
    "display" : "CLOP CLINICA ODONTOLOGICA LTDA ME"
  },
  {
    "code" : "03501566000195",
    "display" : "PREFEITURA MUNICIPAL DE ROCHEDO"
  },
  {
    "code" : "31601909000129",
    "display" : "SERUM HEMATOLOGIA E HEMOTERAPIA LTDA"
  },
  {
    "code" : "18303180000227",
    "display" : "PREFEITURA MUNICIPAL DE CONGONHAS DO NORTE"
  },
  {
    "code" : "78113834000109",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PRANCHITA"
  },
  {
    "code" : "01613136000130",
    "display" : "PREFEITURA MUNICIPAL DE PRADO FERREIRA"
  },
  {
    "code" : "18303263000135",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE SAO SEBASTIAO DO RIO PRETO"
  },
  {
    "code" : "09494245000197",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE UMBUZEIRO"
  },
  {
    "code" : "12442432000131",
    "display" : "FUNDO MUNCIPAL DE SAUDE DE CANAPOLIS"
  },
  {
    "code" : "41522285000108",
    "display" : "PREFEITURA MUNICIPAL DE PATOS PIAUI"
  },
  {
    "code" : "60992427000145",
    "display" : "BENEFICENCIA NIPO BRASILEIRA DE SAO PAULO"
  },
  {
    "code" : "10767573000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE COROATA"
  },
  {
    "code" : "92453851000108",
    "display" : "PREFEITURA MUNICIPAL DE FAXINALZINHO"
  },
  {
    "code" : "15752686000144",
    "display" : "UNIAO DE ENSINO SUPERIOR DO PARA"
  },
  {
    "code" : "31723497000280",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE VENDA NOVA DO IMIGRANTE"
  },
  {
    "code" : "04229615000145",
    "display" : "ODONTO CLINICA ORTOCHRIS SC"
  },
  {
    "code" : "50008812000151",
    "display" : "VALECLIN LABORATORIO DE ANALISES CLINICAS S S LTDA"
  },
  {
    "code" : "62277207000165",
    "display" : "CONVENIOS E PRESTACAO DE SERVICOS MEDICOS S C LTDA"
  },
  {
    "code" : "48505663000194",
    "display" : "SASMEM SOCIEDADE DE ASSISTENCIA MEDICA DE ERMELINO MATARAZZO"
  },
  {
    "code" : "61047007000153",
    "display" : "SOCIEDADE BENEFICIENTE DE COLETA DE SANGUE"
  },
  {
    "code" : "45200623000146",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DO BARREIRO"
  },
  {
    "code" : "05254983000106",
    "display" : "LABORATORIO BIOCLINICO LTDA"
  },
  {
    "code" : "09298629000134",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE GOIOERE"
  },
  {
    "code" : "23066640000108",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA"
  },
  {
    "code" : "13694468000175",
    "display" : "MUNICIPIO DE CORDEIROS"
  },
  {
    "code" : "01676082000151",
    "display" : "SMS DE ANISIO DE ABREU"
  },
  {
    "code" : "06553903000186",
    "display" : "BATALHA PREFEITURA"
  },
  {
    "code" : "27532522000190",
    "display" : "INSTITUTO ASSISTENCIA SERVIDORES ESTADO DO RIO DE JANEIRO"
  },
  {
    "code" : "27165521000155",
    "display" : "MUNICIPIO DE SANTA LEOPOLDINA"
  },
  {
    "code" : "87612784000197",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ALECRIM"
  },
  {
    "code" : "11371157000140",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MUNIZ FERREIRA"
  },
  {
    "code" : "19718410000109",
    "display" : "PREFEITURA MUNICIPAL DE QUELUZITO"
  },
  {
    "code" : "11244505000118",
    "display" : "FUNDO MUNICIPAL DE SAUDE PANAMA"
  },
  {
    "code" : "03771874000130",
    "display" : "VICENLAB LABORATORIO DE ANALISES CLINICAS"
  },
  {
    "code" : "10676422000135",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ANTONIO MARTINS"
  },
  {
    "code" : "92403567000127",
    "display" : "PREFEITURA MUNICIPAL TAQUARUCU DO SUL"
  },
  {
    "code" : "06200472000174",
    "display" : "INSTITUTO DE ONCOLOGIA DO SUL LTDA"
  },
  {
    "code" : "46223764000147",
    "display" : "PREFEITURA MUNICIPAL DE OLEO"
  },
  {
    "code" : "36399764000149",
    "display" : "INSTITUTO DE UROLOGIA DO ESPIRITO SANTO LTDA"
  },
  {
    "code" : "54087440000157",
    "display" : "UNICOM SOCIEDADE DE NEFROLOGIA LTDA"
  },
  {
    "code" : "11190703000146",
    "display" : "PREFEITURA MUNICIPAL DE ITAMBACURI"
  },
  {
    "code" : "34821900000111",
    "display" : "SIND DOS TRABALHADORES RURAIS STA IZABEL"
  },
  {
    "code" : "87317764000193",
    "display" : "SOCIEDADE SULINA DIVINA PROVIDENCIA"
  },
  {
    "code" : "12918197000121",
    "display" : "FUNDO MUNICIPAL DE SAUDE FUMSAUDE"
  },
  {
    "code" : "40637159000136",
    "display" : "FUNDACAO HOSPITALAR DE FEIRA DE SANTANA"
  },
  {
    "code" : "04378626000197",
    "display" : "FUNDACAO UNIVERSIDADE DO AMAZONAS"
  },
  {
    "code" : "63656292000135",
    "display" : "POLICIA MILITAR DO ESTADO DO AMAZONAS"
  },
  {
    "code" : "01815216000178",
    "display" : "FESURV UNIVERSIDADE DE RIO VERDE"
  },
  {
    "code" : "37205760000145",
    "display" : "SECRETARIA ESTRATEGICA DE ESTADO DE ARTICULACAO DA CIDADANIA"
  },
  {
    "code" : "18302315000159",
    "display" : "MUNICIPIO DE TAQUARACU DE MINAS"
  },
  {
    "code" : "83884999000106",
    "display" : "IRMANDADE SENHOR DOS PASSOS E HOSPITAL DE CARIDADE"
  },
  {
    "code" : "06199730000140",
    "display" : "MAKSUD E MAKSUD LTDA"
  },
  {
    "code" : "03025707000140",
    "display" : "INSTITUTO DE PESQUJISA ENSINO E DIAGNOSTICOS DA APAE"
  },
  {
    "code" : "44540649000170",
    "display" : "LABORATORIO DE ANALISE CLINICA OSWALDO CRUZ"
  },
  {
    "code" : "00340991000585",
    "display" : "FUND DE CIENCIA E PESQ MARIA IONE XEREZ VASCONCELOS"
  },
  {
    "code" : "07036175000106",
    "display" : "CENTRO DE ESPECIALIDADE VIDA E SAUDE LTDA"
  },
  {
    "code" : "65705485000164",
    "display" : "APS CONSULTORIA E ADMINISTRACAO DE SERVICOS DE SAUDE LTDA"
  },
  {
    "code" : "47104443000196",
    "display" : "CONGREGACAO DAS IRMANDADES FRANSICANA ALCANTARINAS"
  },
  {
    "code" : "91997072000100",
    "display" : "PREFEITURA MUNCIPAL VISTA GAUCHA"
  },
  {
    "code" : "08293185000181",
    "display" : "DIRETORIA DE SAUDE DA POLICIA MILITAR"
  },
  {
    "code" : "09613736000100",
    "display" : "61 BIS"
  },
  {
    "code" : "48211585000115",
    "display" : "SOCIEDADE BRASILEIRA CAMINHO DE DAMASCO"
  },
  {
    "code" : "79373775000162",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE DOUTOR PEDRINHO"
  },
  {
    "code" : "46634283000124",
    "display" : "PREFEITURA MUNICIPAL DE IPORANGA"
  },
  {
    "code" : "08867856000170",
    "display" : "MEDICAMP PRESTACAO DE SERVICOS MEDICO HOSPITALARES LTDA"
  },
  {
    "code" : "01613283000100",
    "display" : "MUNICIPIO DE SANTAREM"
  },
  {
    "code" : "18307397000124",
    "display" : "PREFEITURA MUNICIPAL DE COLUNA"
  },
  {
    "code" : "18392548000190",
    "display" : "PREFEITURA MUNICIPAL DE CHALE"
  },
  {
    "code" : "12369872000100",
    "display" : "PREFEITURA MUNICIPAL DE PALESTINA"
  },
  {
    "code" : "48555775000150",
    "display" : "OBRA SOCIAL NOSSA SENHORA DA GLORIA FAZENDA DA ESPERANCA"
  },
  {
    "code" : "16740086000129",
    "display" : "PATOLOGIA CLINICA SAO MARCOS LTDA"
  },
  {
    "code" : "10759784000190",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ALIANCA"
  },
  {
    "code" : "36328532000108",
    "display" : "RADIOLOGIA CRANIOFACIAL LTDA"
  },
  {
    "code" : "54012406000113",
    "display" : "UNIMED ARARAS COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "01612745000174",
    "display" : "MUNICIPIO DE IBIAM"
  },
  {
    "code" : "59499251000105",
    "display" : "UNIMED DE CAPIVARI COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "18244418000100",
    "display" : "MUNICIPIO DE IBITURUNA"
  },
  {
    "code" : "76279975000162",
    "display" : "PREFEITURA MUNICIPAL DE UNIFLOR"
  },
  {
    "code" : "03066309000172",
    "display" : "ASSOCIACAO FRANCISCANA DE ASSISTENCIA A SAUDE"
  },
  {
    "code" : "01790944000172",
    "display" : "HOSPITAL GERAL DA POLICIA MILITAR JOSE MARTINIANO DE ALENCAR"
  },
  {
    "code" : "08704475000170",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PAULO AFONSO"
  },
  {
    "code" : "12377521000141",
    "display" : "FUNDO MUNICIPAL DE SAUDE FUMSAUDE"
  },
  {
    "code" : "13952632000105",
    "display" : "FUNDO MUNICPAL DE SAUDE"
  },
  {
    "code" : "92412808000102",
    "display" : "PREFEITURA MUNICIPAL DE MATO CASTELHANO"
  },
  {
    "code" : "00394502009109",
    "display" : "COMANDO DA MARINHA"
  },
  {
    "code" : "63025530009756",
    "display" : "LABORATORIO DE ONCOLOGIA COMPARADA E TRANSLACIONAL"
  },
  {
    "code" : "18296673000104",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PAINEIRAS"
  },
  {
    "code" : "12247755000174",
    "display" : "PREFEITURA MUNICIPAL DE JACUIPE"
  },
  {
    "code" : "05802877000381",
    "display" : "INSTITUICAO DE COOPERACAO INTERMUNICIPAL DO MEDIO PARAOPEBA"
  },
  {
    "code" : "01609404000140",
    "display" : "MUNICIPIO DE DILERMANDO DE AGUIAR"
  },
  {
    "code" : "75771311000153",
    "display" : "PREFEITURA MUNICIPAL DE SAO PEDRO DO IVAI"
  },
  {
    "code" : "01613052000104",
    "display" : "MUNICIPIO DE SERRANOPOLIS DO IGUACU"
  },
  {
    "code" : "40521254000170",
    "display" : "CMP CLINICA MEDICA PEDIATRICA LTDA"
  },
  {
    "code" : "95639472000103",
    "display" : "PREFEITURA MUNICIPAL DE NOVO ITACOLOMI"
  },
  {
    "code" : "77845394000103",
    "display" : "PREFEITURA MUNICIPAL DE NOVA CANTU"
  },
  {
    "code" : "45646726000134",
    "display" : "CRUSAM CRUZEIRO DO SUL SERVICO DE ASSISTENCIA MEDICA S A"
  },
  {
    "code" : "08762310000155",
    "display" : "FMM ODONTOLOGIA INTEGRADA LTDA"
  },
  {
    "code" : "00724052000100",
    "display" : "ANGIOVITA SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "83021832000111",
    "display" : "MUNICIPIO DE MODELO"
  },
  {
    "code" : "92406438000192",
    "display" : "PREFEITURA MUNICIPAL DE TUNAS"
  },
  {
    "code" : "29979036018430",
    "display" : "INSTITUTO NACIONAL DE SEGURO SOCIAL"
  },
  {
    "code" : "23595762000183",
    "display" : "ODONTO SYSTEM PLANOS ODONTOLOGICOS LTDA"
  },
  {
    "code" : "03533726000188",
    "display" : "UNIMED CUIABA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "00622437000167",
    "display" : "CARDIOESTE CLINICA CARDIOLOGICA LTDA"
  },
  {
    "code" : "20263497000148",
    "display" : "POSTO DE COLETA DR ANTONIO REINALDO CAETANO"
  },
  {
    "code" : "20263604000138",
    "display" : "POSTO DE COLETA SAO SEBASTIAO"
  },
  {
    "code" : "11241655000178",
    "display" : "FUNDO MUNICIPAL DE SAUDE SAO GONCALO DOS CAMPOS"
  },
  {
    "code" : "05780109000102",
    "display" : "CLINICA MEDICA EUKINESIS LTDA"
  },
  {
    "code" : "18296699000144",
    "display" : "PREFEITURA MUNICIPAL DE QUARTEL GERAL"
  },
  {
    "code" : "01612568000126",
    "display" : "SMS DE BOA HORA"
  },
  {
    "code" : "47851225000115",
    "display" : "LABORATORIO DE ANALISES CLINICAS DE FERNANDOPOLIS LTDA"
  },
  {
    "code" : "76970359000153",
    "display" : "PREFEITURA MUNICIPAL DE ITAGUAJ"
  },
  {
    "code" : "13069201000197",
    "display" : "FUNDO MUNICIPAL DE SAUDE DO JUNCO DO SERIDO"
  },
  {
    "code" : "11490408000105",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01611210000189",
    "display" : "PREFEITURA MUNICIPAL DE VITORIA BRASIL"
  },
  {
    "code" : "81331480000337",
    "display" : "LABORATORIO DE ANALISES CLINICAS CONTINENTE LTDA EPP"
  },
  {
    "code" : "07931817000122",
    "display" : "CLINICA DE RADIOLOGIA ODONTOLOGICA RENATO LTDA ME"
  },
  {
    "code" : "10225225000108",
    "display" : "UNIMED MACAPA COOPERATIVA DE TRABALHO MEDICO LTDA"
  },
  {
    "code" : "19414183000110",
    "display" : "LEX EMERGENCIAS MEDICAS LTDA EPP"
  },
  {
    "code" : "91891721000275",
    "display" : "LABORATORIO IBERLEO LTDA"
  },
  {
    "code" : "01612776000125",
    "display" : "PREFEITURA MUNICIPAL DE SETE DE SETEMBRO"
  },
  {
    "code" : "00394429002154",
    "display" : "HOSPITAL DE AERONAUTICA DE BELEM"
  },
  {
    "code" : "02995993000104",
    "display" : "CONSORCIO PUBLICO INTERMUNICIPAL DE SAUDE DO ARAGUAIA E TOCA"
  },
  {
    "code" : "60131075000133",
    "display" : "SECLIN SERVICOS DE ANALISES CLINICAS S S LTDA"
  },
  {
    "code" : "73732380000122",
    "display" : "SISTEMA ODONTOLOGICO INTEGRADO LTDA"
  },
  {
    "code" : "30967111000132",
    "display" : "INSTITUTO DE ATENDIMENTO SOCIO EDUCATIVO DO ESPIRITO SANTO"
  },
  {
    "code" : "33641358008307",
    "display" : "SERVICO SOCIAL DA INDUSTRIA"
  },
  {
    "code" : "10579324000180",
    "display" : "CENTRO SOCIAL MIZAEL MONTENEGRO FILHO"
  },
  {
    "code" : "13112669000117",
    "display" : "PREFEITURA MUNICIPAL DE GARARU"
  },
  {
    "code" : "02401609000106",
    "display" : "SAO JULIAO PREFEITURA"
  },
  {
    "code" : "71925515000140",
    "display" : "UNIMED DE CAMPOS DO JORDAO COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "03043461000130",
    "display" : "SAULLO ANALISES CLINICAS S C LTDA"
  },
  {
    "code" : "00394502014870",
    "display" : "COMANDO DA MARINHA"
  },
  {
    "code" : "29186780000198",
    "display" : "LAGO LAB ANALISES CLINICAS LTDA MEIER"
  },
  {
    "code" : "71930226000210",
    "display" : "INTERODONTO SISTEMA DE SAUDE ODONTOLOGICA LTDA"
  },
  {
    "code" : "04351940000186",
    "display" : "CENTRO INTEGRADO DE APOIO PROFISSIONAL"
  },
  {
    "code" : "41055278000143",
    "display" : "CLINICA DE ORTOPEDIA DE BOA VIAGEM"
  },
  {
    "code" : "11140431000170",
    "display" : "GRUPO SERVICOS DE MEDICINA LTDA"
  },
  {
    "code" : "05264634000175",
    "display" : "ONKOS SERVICOS MEDICOS"
  },
  {
    "code" : "07194341000194",
    "display" : "HOFTALON CENTRO DE ESTUDOS E PESQUISA DA VISAO"
  },
  {
    "code" : "11352889000192",
    "display" : "FUNSAUDE FUNDO MUNICIPAL DE SAUDE DO MUNICIPIO DE BOTUPORA"
  },
  {
    "code" : "02965389000135",
    "display" : "MADRE THEODORA ASSISTENCIA MEDICA HOSPITALAR LTDA"
  },
  {
    "code" : "11354569000171",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "03332858000141",
    "display" : "ELNESER GANEN S C LTDA"
  },
  {
    "code" : "87864237000107",
    "display" : "AMBULATORIO EMPRESA CREDEAL MANUFATURA DE PAPEIS LTDA"
  },
  {
    "code" : "13879364000135",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE EUNAPOLIS"
  },
  {
    "code" : "52775392000164",
    "display" : "CENTRO MEDICO STA CASA MISERICORDIA M MIRIM UNIDADE ITAPIRA"
  },
  {
    "code" : "03767881000169",
    "display" : "APC MED CONSULTORIOS MEDICOS SS LTDA"
  },
  {
    "code" : "20439311000169",
    "display" : "ASSOCIACAO MUNICIPAL DE APOIO COMUNITARIO"
  },
  {
    "code" : "18879387000163",
    "display" : "FUNDACAO MEDICO ASSISTENCIAL MAJOR DOMINGOS DE DEUS CORREA"
  },
  {
    "code" : "52343829000190",
    "display" : "SANTA CASA DE MISERICORDIA DE MIGUELOPOLIS"
  },
  {
    "code" : "00893599000130",
    "display" : "GASTRO DIAGNOSTICO LTDA"
  },
  {
    "code" : "06096218000178",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE BENEDITO LEITE"
  },
  {
    "code" : "18313882000100",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOSE DA VARGINHA"
  },
  {
    "code" : "02195093000344",
    "display" : "LABORATORIO FAIMA LTDA"
  },
  {
    "code" : "01178931000147",
    "display" : "CONSORCIO PUBLICO INTERMUNICIPAL DE SAUDE DO CENTRO NOROESTE"
  },
  {
    "code" : "09136896004798",
    "display" : "PREFEITURA MUNICIPAL DE SERRA DA RAIZ"
  },
  {
    "code" : "02073484000124",
    "display" : "PREFEITURA MUNICIPAL DE SANTA TEREZA"
  },
  {
    "code" : "02922535000145",
    "display" : "ASSOCIACAO LUZ DO SOL"
  },
  {
    "code" : "46449682000115",
    "display" : "PREFEITURA MUNICIPAL DE ESTRELA DO NORTE"
  },
  {
    "code" : "00461479000163",
    "display" : "PREVENT SENIOR PRIVATE OPERADORA DE SAUDE LTDA"
  },
  {
    "code" : "73360539000125",
    "display" : "ASSOCIACAO BENEFICIENTE DOS MILITARES ESTADUAIS DE SC ABEPOM"
  },
  {
    "code" : "58476052000119",
    "display" : "UNIDADE MOGIANA DE DIAGNOSTICO POR IMAGEM SS LTDA"
  },
  {
    "code" : "02008255000126",
    "display" : "RODRIGUES SILVA CLINICA ODONTOLOGICA LTDA"
  },
  {
    "code" : "00673210000140",
    "display" : "LABORATORIO BANDEIRANTE DE ANALISES E PESQUISAS CLINICAS LTD"
  },
  {
    "code" : "00571628000147",
    "display" : "DENTAL PLUS CONVENIO ODONTOLOGICO LTDA"
  },
  {
    "code" : "19142700000149",
    "display" : "IESA INSTITUTO DE EDUCACAO SAUDE E ASSISTENCIA SOCIAL DO"
  },
  {
    "code" : "52556412000106",
    "display" : "SOCIEDADE CIVIL DE EDUCACAO BRAZ CUBAS"
  },
  {
    "code" : "00394429000291",
    "display" : "AFA ACADEMIA DA FORCA AEREA SUBDIVISAO DE SAUDE PIRASS"
  },
  {
    "code" : "52204526000197",
    "display" : "UNIODONTO DE PIRACICBA COOP DE TRAB ODONTOLOGICO"
  },
  {
    "code" : "06817658000177",
    "display" : "DENTAL VIP SERVICOS MEDICOS E ODONTOLOGICOS LTDA"
  },
  {
    "code" : "22709109000135",
    "display" : "BENEFICENCIA SOCIAL BOM SAMARITANO"
  },
  {
    "code" : "11671933000127",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SANTA TERESINHA"
  },
  {
    "code" : "46156477000161",
    "display" : "PREFEITURA MUNICIPAL DE COROADOS"
  },
  {
    "code" : "01004254000140",
    "display" : "ORTOCLINICA CLINICA DE TRAUMATOLOGIA S S LTDA"
  },
  {
    "code" : "05341488000134",
    "display" : "FUNDACAO DR HOMERO LIMA MENEZES"
  },
  {
    "code" : "56889454000110",
    "display" : "LABOR MED BATATAIS LAB ANALISES CLINICAS E MICOL LTDA"
  },
  {
    "code" : "00237370000147",
    "display" : "PREFEITURA MUNICIPAL DE ARAPOEMA"
  },
  {
    "code" : "00394494007220",
    "display" : "MINISTERIO DA JUSTICA"
  },
  {
    "code" : "11355924000127",
    "display" : "PROGRAMA MUNICIPAL DE LESOES E FERIDAS CRONICAS"
  },
  {
    "code" : "66073503000103",
    "display" : "UNIMAGEM UNID DIAG POR IMAGEM SAO FRANCISCO DE ASSIS LTDA"
  },
  {
    "code" : "24232886000167",
    "display" : "PRO SAUDE ASSOC BENEFICIENTE ASSIST SOCIAL E HOSPITALAR"
  },
  {
    "code" : "43611490000175",
    "display" : "RHESUS MEDICINA AUXILIAR LTDA"
  },
  {
    "code" : "29138369001380",
    "display" : "MUNICIPIO DE TERESOPOLIS"
  },
  {
    "code" : "12804343000198",
    "display" : "PREFEITURA MUNICIPAL DE PRESIDENTE FIGUEIREDO"
  },
  {
    "code" : "53099149000136",
    "display" : "PREFEITURA MUNICIPAL DE NOVA LUZITANIA"
  },
  {
    "code" : "18338202000103",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE OLARIA"
  },
  {
    "code" : "02743850000105",
    "display" : "FRZ FONOAUDIOLOGIA E GINECOLOGIA LTDA ME"
  },
  {
    "code" : "44445054000136",
    "display" : "PREFEITURA MUNICIPAL DE SANTOPOLIS DO AGUAPEI"
  },
  {
    "code" : "11664446000137",
    "display" : "CLINICA DE FISIOTERAPIA MUNICIPAL DE PACAJA"
  },
  {
    "code" : "13320152000113",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "75498576000120",
    "display" : "PM DE SAO CARLOS DO IVAI"
  },
  {
    "code" : "67662544000190",
    "display" : "PREFEITURA MUNICIPAL DE EMILIANOPOLIS"
  },
  {
    "code" : "75845545000106",
    "display" : "PREFEITURA MUNICIPAL DE CAFEARA"
  },
  {
    "code" : "94444247000140",
    "display" : "PREFEITURA MUNICIPAL DE SAO JOAO DO POLESINE"
  },
  {
    "code" : "01111142000199",
    "display" : "CONSORCIO INTERM SAUDE MUNIC MICROREGIAO ALTO SAPUCAI"
  },
  {
    "code" : "25458696000125",
    "display" : "NUCLEO DE FISIOTERAPIA PAMPULHA"
  },
  {
    "code" : "10822771000118",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MORRO DO CHAPEU"
  },
  {
    "code" : "11822633000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE JAGUARE"
  },
  {
    "code" : "68804434000188",
    "display" : "LABORATORIO DAUMAS LTDA"
  },
  {
    "code" : "46223756000109",
    "display" : "PREFEITURA MUNICIPAL DE TEJUPA"
  },
  {
    "code" : "10421872000187",
    "display" : "PREFEITURA MUNICIPAL DE IGAPORA"
  },
  {
    "code" : "91693333000107",
    "display" : "PREFEITURA MUNICIPAL DE POCO DAS ANTAS"
  },
  {
    "code" : "92402510000103",
    "display" : "PREFEITURA MUNICIPAL DE RELVADO"
  },
  {
    "code" : "01408177000194",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PRADO"
  },
  {
    "code" : "00463568000149",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SANCLERLANDIA"
  },
  {
    "code" : "10367110000140",
    "display" : "VANNUTC ROCHA E SIA LTDA"
  },
  {
    "code" : "92000231000113",
    "display" : "PREFEITURA MUNICIPAL DE IBARAMA"
  },
  {
    "code" : "04215147000150",
    "display" : "PREFEITURA MUNICIPAL DE WESTFALIA"
  },
  {
    "code" : "17953332000193",
    "display" : "PREFEITURA MUNICIPAL DE CARRANCAS"
  },
  {
    "code" : "57656662000131",
    "display" : "ALFREDO TRANJAN CENTRO OFTALMOLOGICO LTDA"
  },
  {
    "code" : "05593119000139",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "02192867000111",
    "display" : "CLIGIM CLINICA DE GINECOLOGIA LTDA"
  },
  {
    "code" : "18338129000170",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BELMIRO BRAGA"
  },
  {
    "code" : "92454818000100",
    "display" : "PREFEITURA MUNICIPAL DE BOQUEIRAO DO LEAO"
  },
  {
    "code" : "44831733000143",
    "display" : "PREFEITURA DA ESTANCIA HIDROMINERAL DE AGUAS DA PRATA"
  },
  {
    "code" : "01130277000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE DAVINOPOLIS"
  },
  {
    "code" : "08571008000110",
    "display" : "SAUDESEG SISTEMAS DE SAUDE LTDA"
  },
  {
    "code" : "44518405000191",
    "display" : "PREFEITURA MUNICIPAL DE ALVINLANDIA"
  },
  {
    "code" : "18307496000106",
    "display" : "PREFEITURA MUNICIPAL DE SARDOA"
  },
  {
    "code" : "44544906000142",
    "display" : "PREFEITURA MUNICIPAL DE BORA"
  },
  {
    "code" : "01607538000121",
    "display" : "HOSPITAL CARDIOLOGICO COSTANTINI LTDA"
  },
  {
    "code" : "45192564000101",
    "display" : "PREFEITURA MUNICIPAL DE SILVEIRAS"
  },
  {
    "code" : "46643474000152",
    "display" : "PREFEITURA MUNICIPAL DE PARAIBUNA"
  },
  {
    "code" : "01613077000108",
    "display" : "PREFEITURA MUNICIPAL DE PERIQUITO"
  },
  {
    "code" : "05668667000180",
    "display" : "14 SECRETARIA DE ESTADO DO DESENVOLVIMENPO REGIONAL"
  },
  {
    "code" : "00913443000173",
    "display" : "RENAULT DO BRASIL SA"
  },
  {
    "code" : "54384631000180",
    "display" : "ASSOCIACAO DOS FORNECEDORES DE CANA DE PIRACICABA"
  },
  {
    "code" : "11795563000130",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DO ACARAU"
  },
  {
    "code" : "18338194000103",
    "display" : "PREFEITURA MUNICIPAL DE MATIAS BARBOSA"
  },
  {
    "code" : "92123900000144",
    "display" : "PREFEITURA MUNICIPAL DE LINHA NOVA"
  },
  {
    "code" : "11472475000105",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CUPIRA"
  },
  {
    "code" : "01127430000131",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ANHANGUERA"
  },
  {
    "code" : "44441475000199",
    "display" : "PREFEITURA MUNICIPAL DE GLICERIO"
  },
  {
    "code" : "46634416000162",
    "display" : "CENTRAL DE REGULACAO RIVERSUL"
  },
  {
    "code" : "11180067000171",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ANAPU"
  },
  {
    "code" : "40566259000119",
    "display" : "LIMA BONFIM SOCIEDADE CIVIL LTDA"
  },
  {
    "code" : "01862347000106",
    "display" : "INSTITUTO DE OLHOS FABIO VIEIRA S S"
  },
  {
    "code" : "10908031000107",
    "display" : "EMILIO OGAYA JORKE"
  },
  {
    "code" : "13704973000153",
    "display" : "IRAPUAN GONZAGA CARNEIRO"
  },
  {
    "code" : "44544898000134",
    "display" : "PREFEITURA MUNICIPAL DE OSCAR BRESSANE"
  },
  {
    "code" : "06554216000185",
    "display" : "PM DE GILBUES"
  },
  {
    "code" : "00738236000120",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DA MATA LESTE"
  },
  {
    "code" : "95725024000114",
    "display" : "MUNICIPIO DE RAMILANDIA"
  },
  {
    "code" : "80872476000151",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PATO BRANCO"
  },
  {
    "code" : "11113324000152",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01606604000149",
    "display" : "FUNDO MUNICIPAL DE SAUDE BARRA DO PIRAI"
  },
  {
    "code" : "50739135000141",
    "display" : "SOBAM CENTRO MEDICO HOSPITALAR LTDA"
  },
  {
    "code" : "07556717000163",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE LUZIANIA"
  },
  {
    "code" : "39181094000188",
    "display" : "MED IMAGEM ULTRA SONOGRAFIA E RADIOLOGIA LTDA"
  },
  {
    "code" : "08562523000133",
    "display" : "HSCOR SERVICOS DE HEMODINAMICA DE DUQUE DE CAXIAS LTDA"
  },
  {
    "code" : "00358098000153",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE AMCESPAR"
  },
  {
    "code" : "97457790000170",
    "display" : "NUCLEO TERAPEUTICO MENNO SIMONS"
  },
  {
    "code" : "13862190000106",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "01528506000130",
    "display" : "PREFEITURA MUNICIPAL DE IPIGUA"
  },
  {
    "code" : "46543781000161",
    "display" : "SOCIEDADE ASSISTENCIAL BANDEIRANTES"
  },
  {
    "code" : "02801291000142",
    "display" : "SOCIEDADE REGIONAL DE EDUCACAO E CULTURA LTDA"
  },
  {
    "code" : "33476276000108",
    "display" : "SOCIEDADE BENEFICENCIA HUMBOLDT"
  },
  {
    "code" : "47363304000187",
    "display" : "ASSOCIACAO PRO REINTEGRACAO SOCIAL DA CRIANCA"
  },
  {
    "code" : "68313246000157",
    "display" : "INSTITUTO CAMPINAS DE DIAGNOSTICOS SC LTDA"
  },
  {
    "code" : "74215195000123",
    "display" : "AMHPLA COOPERATIVA DE ASSISTENCIA MEDICA"
  },
  {
    "code" : "32507345000122",
    "display" : "SR BIANCO ULTRASSONOGRAFIA E DIAGNOSTICO LTDA"
  },
  {
    "code" : "75424507000171",
    "display" : "MUNICIPIO DE URAI"
  },
  {
    "code" : "09184954000176",
    "display" : "GRIEBELER TISSOT LTDA"
  },
  {
    "code" : "07489901000138",
    "display" : "NATCLIN SERVICOS LABORATORIAIS LTDA ME"
  },
  {
    "code" : "09004612000127",
    "display" : "MATHIAS ODONTOLOGIA LTDA ME"
  },
  {
    "code" : "07622498000173",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CASINHAS"
  },
  {
    "code" : "01572597000101",
    "display" : "PREFEITURA MUNICIPAL DE TRABIJU"
  },
  {
    "code" : "22675359000100",
    "display" : "UNIVERSIDADE ESTADUAL DE MONTES CLAROS"
  },
  {
    "code" : "88714761000156",
    "display" : "GINECITO SERVICO DE GINECOLOGIA E CITOLOGIA LTDA"
  },
  {
    "code" : "11629975000108",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CAMPO FORMOSO"
  },
  {
    "code" : "05917175000181",
    "display" : "CLINICA NEUROLOGICA E CARDIOLOGICA"
  },
  {
    "code" : "60120458000106",
    "display" : "LABORATORIO CLINICO TRIANALISES LTDA"
  },
  {
    "code" : "06577902000171",
    "display" : "MANOEL MUNIZ DO BONFIM SC LTDA"
  },
  {
    "code" : "10534604000171",
    "display" : "NEUROCARE SERVICOS NEUROLOGICOS LTDA"
  },
  {
    "code" : "75517151000110",
    "display" : "UNIPAR UNIVERSIDADE PARANAENSE"
  },
  {
    "code" : "04272269000188",
    "display" : "CDL CENTRO DIAGNOSTICO DA LEOPOLDINA LTDA"
  },
  {
    "code" : "10589928000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BOM JARDIM"
  },
  {
    "code" : "15201734000106",
    "display" : "ECCO EMERGENCIAS CLINICAS CIRURGICAS OBSTETRICAS LTDA"
  },
  {
    "code" : "33041062000109",
    "display" : "SUL AMERICA COMPANHIA NACIONAL DE SEGUROS"
  },
  {
    "code" : "03101038000149",
    "display" : "KDOCTOR PRESTACAO DE SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "00861584000190",
    "display" : "CENTRO CLINICO SANTA MARIA S S LTDA"
  },
  {
    "code" : "82911249000628",
    "display" : "SAE SERVICO DE ATENDIMENTO ESPECIALIZADO"
  },
  {
    "code" : "02932524000146",
    "display" : "SEASDH DEGASE CENTRO DE ATENDIMENTO INTEGRADO CAI BAIXADA"
  },
  {
    "code" : "18392514000103",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SAO JOSE DO MANTIMENTO"
  },
  {
    "code" : "18116178000168",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DE PIRAPAMA"
  },
  {
    "code" : "44733608000362",
    "display" : "PREFEITURA MUNICIPAL DE INDAIATUBA"
  },
  {
    "code" : "02744546000182",
    "display" : "SMS DE SAO MIGUEL DO FIDALGO"
  },
  {
    "code" : "82377235000161",
    "display" : "MARCELO DOFF SOTTA LABORATORIO ME"
  },
  {
    "code" : "31826571000103",
    "display" : "OTORRINOS REUNIDOS LTDA"
  },
  {
    "code" : "87566188000118",
    "display" : "PREFEITURA MUNICIPAL DE PEJUCARA"
  },
  {
    "code" : "11153600000106",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BOQUEIRAO"
  },
  {
    "code" : "03565359000102",
    "display" : "INSTITUTO DE TERAPIAS DO CORPO CHRISTINE MARIE LTDA"
  },
  {
    "code" : "65084717000104",
    "display" : "FAN ORTOPEDIA E TRAUMATOLOGIA LTDA"
  },
  {
    "code" : "96291141007940",
    "display" : "SECRETARIA DA ADMINISTRACAO PENITENCIARIA DE SAO PAULO"
  },
  {
    "code" : "03591002000190",
    "display" : "SESC ADMINISTRACAO REGIONAL NO ESTADO DA BAHIA"
  },
  {
    "code" : "21368303000131",
    "display" : "HOSPITAL E MATERNIDADE SAO VICENTE DE PAULO"
  },
  {
    "code" : "09579219000161",
    "display" : "PELOTAO ESPECIAL DE FRONTEIRA COMANDO RORAIMA"
  },
  {
    "code" : "08831289000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE LAJEDO"
  },
  {
    "code" : "02831640000179",
    "display" : "HEMOLAD SERVICOS DE HEMOTERAPIA E HEMATOLOGIA LTDA"
  },
  {
    "code" : "04207526000106",
    "display" : "PREFEITURA MUNICIPAL DE NOVO XINGU"
  },
  {
    "code" : "10825827000198",
    "display" : "ANDERSON C DA SILVA ME"
  },
  {
    "code" : "10339635000171",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ARCOVERDE"
  },
  {
    "code" : "27293893000167",
    "display" : "SOCIEDADE BENEFICENTE SAO VICENTE DE PAULA"
  },
  {
    "code" : "78600491000107",
    "display" : "LUNARDELLI PREFEITURA MUNICIPAL"
  },
  {
    "code" : "01617873000100",
    "display" : "PREFEITURA MUNICIPAL DE HERVEIRAS"
  },
  {
    "code" : "19613124000170",
    "display" : "LABORATORIO DE ANALISE CLINICA DE IPATINGA LTDA"
  },
  {
    "code" : "01613208000149",
    "display" : "PREFEITURA MUNICIPAL DE NAQUE"
  },
  {
    "code" : "06554950000144",
    "display" : "SMS DE VARZEA GRANDE"
  },
  {
    "code" : "80927551000134",
    "display" : "CRENCRI CENTRO DE RECUPERACAO NOVAS DE CRISTO"
  },
  {
    "code" : "03793276000162",
    "display" : "BIOGASTRO CENTRO DE VIDEOENDOSCOPIA DIAGNOSTICA E TERAPEUTIC"
  },
  {
    "code" : "75845495000159",
    "display" : "PREFEITURA MUNICIPAL DE FLORESTOPOLIS"
  },
  {
    "code" : "95561080000160",
    "display" : "MUNICIPIO DE NOVA SANTA BARBARA"
  },
  {
    "code" : "97522485000115",
    "display" : "U R M DE REABILITACAO MUNICIPAL"
  },
  {
    "code" : "08143026000109",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DE PEDRAS"
  },
  {
    "code" : "02219391000165",
    "display" : "RPJ FISIOTERAPEUTAS ASSOCIADOS LTDA ME"
  },
  {
    "code" : "84711092000108",
    "display" : "ACE ASSOCIACAO CATARINENSE DE ENSINO"
  },
  {
    "code" : "63025530002077",
    "display" : "UNIVERSIDADE DE SAO PAULO"
  },
  {
    "code" : "08587099000181",
    "display" : "SOCIEDADE PROFESSOR HEITOR CARRILHO"
  },
  {
    "code" : "40799652000152",
    "display" : "SECRETARIA DE ESTADO DA JUSTICA E DA CIDADANIA"
  },
  {
    "code" : "03079248000188",
    "display" : "PREFEITURA MUNCIPAL DE JOAO LISBOA"
  },
  {
    "code" : "06554133000196",
    "display" : "PM DE MARCOS PARENTE"
  },
  {
    "code" : "06958704000158",
    "display" : "WHITE ODONTO CLINICA LTDA"
  },
  {
    "code" : "45876208000107",
    "display" : "CENTRO DE HEMATOLOGIA DE SAO PAULO"
  },
  {
    "code" : "01138551000189",
    "display" : "PREFEITURA MUNICIPAL DE ALMAS"
  },
  {
    "code" : "18259374000191",
    "display" : "PREFEITURA MUNICIPAL DE CASCALHO RICO"
  },
  {
    "code" : "01100989000259",
    "display" : "PREVIMAGEM LTDA"
  },
  {
    "code" : "24449225000198",
    "display" : "UNIMED CARUARU COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "69115442000180",
    "display" : "OPHTHAL HOSPITAL ESPECIALIZADO LTDA"
  },
  {
    "code" : "42123885000166",
    "display" : "CENTRO DE FORMACAO PROFISSIONAL BEZERRA DE ARAUJO LTDA"
  },
  {
    "code" : "07899085000130",
    "display" : "SERVICO DE ASSISTENCIA ODONTOLOGICA"
  },
  {
    "code" : "01614602000100",
    "display" : "PREFEITURA MUNICIPAL DE BERIZAL"
  },
  {
    "code" : "13894886000106",
    "display" : "MUNICIPIO DE MANOEL VITORINO"
  },
  {
    "code" : "84413400000119",
    "display" : "ASSOCIACAO DOS POVOS INDIGENAS DO OIAPOQUE"
  },
  {
    "code" : "87502902000104",
    "display" : "PREFEITURA MUNICIPAL DE NOVA ARACA"
  },
  {
    "code" : "34306902000172",
    "display" : "ACIJ ARTROSCOPIA E CIRURGIA DO JOELHO S C LTDA"
  },
  {
    "code" : "13808126000139",
    "display" : "SANTA CASA DE MISERICORDIA DE ANTAS"
  },
  {
    "code" : "33917568000120",
    "display" : "CLINICA SANTA HELENA SC LTDA"
  },
  {
    "code" : "07868234000102",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PAUDALHO"
  },
  {
    "code" : "42401588000135",
    "display" : "SOCIEDADE DE EDUCACAO E ASSITENCIA REALENGO"
  },
  {
    "code" : "00476612000155",
    "display" : "CONSORCIO PUBLICO INTERMUNICIPAL DE SAUDE DO NORTE PIONEIRO"
  },
  {
    "code" : "02709296000140",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE"
  },
  {
    "code" : "46018707000398",
    "display" : "CENTRO MEDICO HOSPITALAR DE VILA VELHA S A"
  },
  {
    "code" : "06554976000192",
    "display" : "PREFEITURA DE AGRICOLANDIA"
  },
  {
    "code" : "43464031000106",
    "display" : "SANATORIO ISMAEL"
  },
  {
    "code" : "92045129000134",
    "display" : "CENTRO DE FISIOTERAPIA VALE DOS SINOS LTDA"
  },
  {
    "code" : "14147920000141",
    "display" : "MUNICIPIO DE ITAJU DO COLONIA"
  },
  {
    "code" : "13266929000109",
    "display" : "HOSPITAL SOBABY LTDA"
  },
  {
    "code" : "10605983000143",
    "display" : "FUNDACAO DE SAUDE DE RIO CLARO"
  },
  {
    "code" : "44311132000100",
    "display" : "CLINIMATER SERV DE ATENDIMENTO MED E CIRURGICO SC LTDA"
  },
  {
    "code" : "69120251000106",
    "display" : "CLINICA NAUFAL LTDA FIL 01"
  },
  {
    "code" : "10225695000163",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE AGRESTINA"
  },
  {
    "code" : "03106048000177",
    "display" : "ODONCARE ASSISTENCIA ODONTOLOGICA SS LTDA"
  },
  {
    "code" : "09263736000127",
    "display" : "POLO DE ACADEMIA DE SAUDE"
  },
  {
    "code" : "05084690000209",
    "display" : "GEBRAMED"
  },
  {
    "code" : "11402239000104",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CAMPESTRE DO MARANHAO"
  },
  {
    "code" : "11690819000144",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "06553994000150",
    "display" : "SMS DE SAO FRANCISCO DO PIAUI"
  },
  {
    "code" : "46918280000112",
    "display" : "INSTITUTO RADIODIAGNOSTICO RIO PRETO SC LTDA"
  },
  {
    "code" : "15174691000117",
    "display" : "CLINICA DE ACIDENTADOS TRAUMATOLOGICOS E ORTOPEDICOS"
  },
  {
    "code" : "73611360000101",
    "display" : "PRONCORDIS PRONTO ATEND CARDIOLOGICO LTDA"
  },
  {
    "code" : "95860193000167",
    "display" : "LABORATORIO CIENTIFICO LTDA"
  },
  {
    "code" : "28126548000100",
    "display" : "CLINICA ODONTOLOGICA BAMBI LTDA"
  },
  {
    "code" : "14234868000160",
    "display" : "FUNDACAO HOSPITALAR E MATERNIDADE SANTA CECILIA"
  },
  {
    "code" : "05292982000156",
    "display" : "FUNDACAO ANTONIO JORGE DINO"
  },
  {
    "code" : "12066257000125",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BELO ORIENTE"
  },
  {
    "code" : "28566727000150",
    "display" : "ASSOCIACAO BENEFICENTE SANTA RITA"
  },
  {
    "code" : "40297269000104",
    "display" : "LIFE IMAGEM DIAGNOSTICO POR IMAGEM E CLINICA MEDICA LTDA"
  },
  {
    "code" : "11152150000137",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE GOIAS"
  },
  {
    "code" : "88051412000282",
    "display" : "LABORATORIO NSDOS ANJOS LTDACACHO"
  },
  {
    "code" : "09579079000121",
    "display" : "SECRETARIA DA ASSISTENCIA SOCIAL E CIDADANIA SASC"
  },
  {
    "code" : "00688535000105",
    "display" : "CONSORCIO INTERMUNICIPAL DE GESTAO E SAUDE DA MICROREGIAO DO"
  },
  {
    "code" : "03779133007966",
    "display" : "SERVICO SOCIAL DA INDUSTRIA"
  },
  {
    "code" : "20263505000156",
    "display" : "LABORATORIO CENTRAL DE PATOLOGIA E HEMATOLOGIA CLINICA"
  },
  {
    "code" : "91566893000192",
    "display" : "MUNICIPIO DE FAGUNDES VARELA"
  },
  {
    "code" : "04456866000162",
    "display" : "POLLYANA PATRICIA CHAVES SILVA"
  },
  {
    "code" : "01081782000101",
    "display" : "CLINICA DE OLHOS VEDERE S C LTDA"
  },
  {
    "code" : "47181508000105",
    "display" : "NKB SAO PAULO LAVORATORIO DE ANALISES CLINICAS LTDA"
  },
  {
    "code" : "07254043000142",
    "display" : "CENTRO MEDICO JOSE ERONILDES DOS SANTOS LTDA"
  },
  {
    "code" : "32090573000140",
    "display" : "GASTROENDO SERVICOS MEDICOS S C LTDA"
  },
  {
    "code" : "79724423000104",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "08419017000190",
    "display" : "LABORLIZ LABORATORIO DE ANALISES CLINICAS S S LTDA II"
  },
  {
    "code" : "04128347000175",
    "display" : "BAYAO DIAGNOSTICOS POR IMAGEM LTDA"
  },
  {
    "code" : "11353961000104",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "30101000000149",
    "display" : "LABORATORIO KRAMER LTDA"
  },
  {
    "code" : "06554851000162",
    "display" : "PM DE PALMEIRAIS"
  },
  {
    "code" : "06554414000149",
    "display" : "PREFEITURA MUNICIPAL DE PORTO"
  },
  {
    "code" : "06553606000130",
    "display" : "HOSP DR JOSE DA ROCHA FURTADO"
  },
  {
    "code" : "09343691000109",
    "display" : "VIGILANCIA SANITARIA"
  },
  {
    "code" : "01629809000140",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "03507415002864",
    "display" : "CADEIA PUBLICA FEMININA DE CACERES"
  },
  {
    "code" : "12116566000162",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIONAL DE TAUA CPSMT"
  },
  {
    "code" : "90260480000112",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "25063959000105",
    "display" : "PREFEITURA MUNICIPAL DE CAMPOS LINDOS"
  },
  {
    "code" : "01757902000130",
    "display" : "UNIVACO UNIAO EDUCACIONAL DO VALE DO ACO S A"
  },
  {
    "code" : "00905312000144",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DO NORTE DE MINAS"
  },
  {
    "code" : "80622319000198",
    "display" : "PREFEITURA MUNICIPAL DE SERRA ALTA"
  },
  {
    "code" : "53310793000101",
    "display" : "PREFEITURA MUNICIPAL DE SAGRES"
  },
  {
    "code" : "15155336000109",
    "display" : "ASSOCIACAO NACIONAL DE INSTRUCAO ANI"
  },
  {
    "code" : "16888315000157",
    "display" : "UNIVERSIDADE FEDERAL DOS VALES DO JEQUITINHONHA E MUCURI"
  },
  {
    "code" : "47074851000142",
    "display" : "FUNDACAO PADRE ALBINO"
  },
  {
    "code" : "11076656000104",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "33726472000185",
    "display" : "SOCIEDADE DE ASSISTENCIA E CULTURA SAGRADO CORACAO DE JESUS"
  },
  {
    "code" : "00843130000196",
    "display" : "SIND TRAB RURAIS DE OEIRAS"
  },
  {
    "code" : "60499365000134",
    "display" : "FUNDACAO LEONOR DE BARROS CAMARGO"
  },
  {
    "code" : "05417334000189",
    "display" : "INTEROFTALMO SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "08280570000194",
    "display" : "CENTRO DE ANALISES CLINICAS DO ALECRIM LTDA"
  },
  {
    "code" : "18303248000197",
    "display" : "PREFEITURA MUNCIPAL DE SANTO ANTONIO DO RIO ABAIXO"
  },
  {
    "code" : "25223983000156",
    "display" : "PREFEITURA MUNICIPAL DE MONTEZUMA"
  },
  {
    "code" : "00394429000968",
    "display" : "GRUPO DE SAUDE DE FLORIANOPOLIS BASE AEREA DE FLORIANOPOLIS"
  },
  {
    "code" : "92740539000103",
    "display" : "ASSOCIACAO PORTUGUESA DE BENEFICENCIA"
  },
  {
    "code" : "01367770000130",
    "display" : "FUNDACAO UNIVERSIDADE DO ESTADO DE MATO GROSSO"
  },
  {
    "code" : "44493429000133",
    "display" : "CONSORCIO INTERMUNICIPAL NOVO VALE HISTORICO"
  },
  {
    "code" : "45725355000186",
    "display" : "PREFEITURA MUNICIPAL DE MARABA PAULISTA"
  },
  {
    "code" : "76717040000110",
    "display" : "PARANA CLINICAS PLANOS DE SAUDE SA"
  },
  {
    "code" : "75483230000158",
    "display" : "PM DE SANTO ANTONIO DO CAIUA"
  },
  {
    "code" : "95684536000180",
    "display" : "PREFEITURA MUNICIPAL LARANJAL"
  },
  {
    "code" : "26989350052698",
    "display" : "FUNDACAO NACIONAL DE SAUDE"
  },
  {
    "code" : "87613246000117",
    "display" : "PREFEITURA MUNICIPAL DE AUGUSTO PESTANA"
  },
  {
    "code" : "21187075000101",
    "display" : "FUNDACAO MUNICIPAL DE SAUDE DE PIRAPETINGA"
  },
  {
    "code" : "76972082000106",
    "display" : "PM DIAMANTE DO NORTE"
  },
  {
    "code" : "02482005000123",
    "display" : "TRIBUNAL REGIONAL DO TRABALHO DA 12A REGIAO"
  },
  {
    "code" : "90221524000103",
    "display" : "PREFEITURA MUNICIPAL DE DOISLAJEADOS"
  },
  {
    "code" : "47826763000150",
    "display" : "MUNICIPIO DE FERNANDO PRESTES"
  },
  {
    "code" : "02262236000121",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CAMPESTRE DE GOIAS"
  },
  {
    "code" : "10834118000179",
    "display" : "FUNDACAO SAUDE DO ESTADO DO RIO DE JANEIRO"
  },
  {
    "code" : "50480953000172",
    "display" : "UNIMED DE LIMEIRA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "94444346000122",
    "display" : "MUNICIPIO DE PINHAL GRANDE"
  },
  {
    "code" : "05631031000407",
    "display" : "MUNICIPIO DE SITIO NOVO"
  },
  {
    "code" : "02402112000102",
    "display" : "IGREJA PRESBITERIANA DE SAO GABRIEL DA CACHOEIRA"
  },
  {
    "code" : "11457024000190",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CATURITE"
  },
  {
    "code" : "09073271000141",
    "display" : "MUNICIPIO DE CAMALAU"
  },
  {
    "code" : "01999898000116",
    "display" : "CONSORCIO INTERMUNICIPAL MULTISSETORIAL ENTORNO DO CAPARAO"
  },
  {
    "code" : "95995247000100",
    "display" : "MUNICIPIO DE ARVOREDO"
  },
  {
    "code" : "26989350001783",
    "display" : "FUNDACAO NACIONAL DE SAUDE"
  },
  {
    "code" : "42472407000161",
    "display" : "CASA GERIATRICA PAISSANDU"
  },
  {
    "code" : "44474898000105",
    "display" : "ASSOCIACAO DE ENSINO DE MARILIA"
  },
  {
    "code" : "92736040000114",
    "display" : "SOCIEDADE LITERARIA E CARITATIVA SANTO AGOSTINHO"
  },
  {
    "code" : "05399250000160",
    "display" : "FUNDACAO VIVER COM DIGNIDADE"
  },
  {
    "code" : "18715532000170",
    "display" : "POLICIA CIVIL DO ESTADO DE MINAS GERAIS"
  },
  {
    "code" : "37425683000139",
    "display" : "VIGILANCIA SANITARIA MUNICIPAL"
  },
  {
    "code" : "18309724000349",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "84745389000194",
    "display" : "PREFEITURA DO MUNICIPIO DE SAO FELIPE DOESTE"
  },
  {
    "code" : "11234780000584",
    "display" : "UNIVERSIDADE FEDERAL DA FRONTEIRA SUL"
  },
  {
    "code" : "04994418000112",
    "display" : "ASOCIACAO HOSPITALAR VILA NOVA"
  },
  {
    "code" : "25108291000167",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ADELANDIA"
  },
  {
    "code" : "04776324000177",
    "display" : "LABORATORIO MODELO DE ANALIOSES CLINICAS LTDA FILIAL 01"
  },
  {
    "code" : "13130497000104",
    "display" : "SECRETARIA DE ESTADO DA EDUCACAO"
  },
  {
    "code" : "20267427000168",
    "display" : "FUNDACAO DE SERVICOS DE SAUDE DE DOURADOS FUNSAUD"
  },
  {
    "code" : "15194004000125",
    "display" : "FUNDACAO JOSE SILVEIRA"
  },
  {
    "code" : "87488938000180",
    "display" : "MUNICIPIO DE DONA FRANCISCA"
  },
  {
    "code" : "40738999000195",
    "display" : "UNIVERSIDADE ESTADUAL DE SANTA CRUZ"
  },
  {
    "code" : "00394684000153",
    "display" : "SUBSECRETARIA DE SEGURANCA E SAUDE"
  },
  {
    "code" : "45359213000142",
    "display" : "UNIMED DE SAO CARLOS COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "00338763000147",
    "display" : "PLENA SAUDE LTDA"
  },
  {
    "code" : "46004883000290",
    "display" : "FUNDACAO DE AMPARO AO ENSINO E PESQUISA"
  },
  {
    "code" : "29527074000162",
    "display" : "LABORATORIO DEIVISSON DE ANALISES CLINICAS LTDA"
  },
  {
    "code" : "01058207000180",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE CIS GRAO MOGOL"
  },
  {
    "code" : "26107999000166",
    "display" : "ADRIANA APARECIDA MASSUCHETTI"
  },
  {
    "code" : "05483912000185",
    "display" : "ESTADO DO MARANHAO PROCURADORIA GERAL"
  },
  {
    "code" : "00396895007138",
    "display" : "MINISTERIO DA AGRICULTURA PECUARIA E ABASTECIMENTO"
  },
  {
    "code" : "09216627000159",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SANTA MARIA DA BOA VISTA"
  },
  {
    "code" : "07790319000107",
    "display" : "S I T SISTEMAS HOSPITALARES E CONSULTORIOS MEDICOS LTDA"
  },
  {
    "code" : "85377174000120",
    "display" : "UNIMED LITORAL COOPERATIVA DE TRABALHO MEDICO DA REGIAO"
  },
  {
    "code" : "61956496000166",
    "display" : "CENTRO DE VALORIZACAO DA VIDA"
  },
  {
    "code" : "51921518000107",
    "display" : "LABORATORIO DEBA LTDA"
  },
  {
    "code" : "07489346000225",
    "display" : "NOVO RUMO SAUDE DIAGNOSTICOS POR IMAGEM LTDA"
  },
  {
    "code" : "47947429000154",
    "display" : "CLINICA RASKIN LTDA"
  },
  {
    "code" : "09794975000103",
    "display" : "FUNDACAO DE SAUDE AMAURY DE MEDEIROS"
  },
  {
    "code" : "18338277000194",
    "display" : "PREFEITURA MUNICIPAL DE SANTANA DO DESERTO"
  },
  {
    "code" : "50441419000157",
    "display" : "INSTITUTO SANTA ROSA LTDA"
  },
  {
    "code" : "02751762000155",
    "display" : "IGOR CESAR MARTINS DE OLIVEIRA"
  },
  {
    "code" : "12986520000102",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE ARACATI CPSM"
  },
  {
    "code" : "82658840000100",
    "display" : "LABORATORIO DE ANALISES CLINICAS DAS NACOES"
  },
  {
    "code" : "00757246000293",
    "display" : "CLINICA DE RADIOLOGIA ODONTOLOGICA J T LTDA"
  },
  {
    "code" : "01571791000172",
    "display" : "INSTITUTO POTIGUAR DE OFLTALMOLOGIA LTDA EPP"
  },
  {
    "code" : "05131180000164",
    "display" : "PREFEITURA MUNICIPAL DE OBIDOS"
  },
  {
    "code" : "94726353000117",
    "display" : "CENTRO MUNICIPAL DE SAUDE BOM PROGRESSO"
  },
  {
    "code" : "06137183000178",
    "display" : "BIOFAST MEDICINA E SAUDE LTDA"
  },
  {
    "code" : "01612565000273",
    "display" : "PREFEITURA DE BARRA DALCANTARA"
  },
  {
    "code" : "41080888000105",
    "display" : "DIOMEDES BARBOSA CLINICA DE OLHOS LTDA ME"
  },
  {
    "code" : "18229151000181",
    "display" : "PREFEITURA MUNICIPAL DE BANDEIRANTES"
  },
  {
    "code" : "14544688000185",
    "display" : "LABORATORIO LISBOA PATOLOGIA CLINICA LTDA"
  },
  {
    "code" : "13150314000112",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "13805528000260",
    "display" : "MATA DE SAO JOAO PREFEITURA"
  },
  {
    "code" : "07333598000180",
    "display" : "CONSORCIO INTERMUNICIPAL MULTIFINALITARIO DO ENTORNO DE SALI"
  },
  {
    "code" : "42271262000130",
    "display" : "CENTRO DE MEDICINA NUCLEAR DA GUANABARA LTDA"
  },
  {
    "code" : "03308208000160",
    "display" : "CEBRAPA SC LTDA"
  },
  {
    "code" : "01205393000132",
    "display" : "CENTRO DE TRATAMENTO DE DOENCAS OCULARES SC"
  },
  {
    "code" : "92123926000192",
    "display" : "POSTO DE SAUDE DE ALTO FELIZ"
  },
  {
    "code" : "11308894000106",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "04215199000126",
    "display" : "PREFEITURA MUNICIPAL DE BOA VISTA DO INCRA"
  },
  {
    "code" : "33390881000153",
    "display" : "TIJUCA SERVICO DE ASSISTENCIA MEDICO CIRURGICA INFANTIL LTDA"
  },
  {
    "code" : "87054359000120",
    "display" : "SERDIL SERVICO ESPECIALIZADO EM RADIODIAGNOSTICO LTDA"
  },
  {
    "code" : "52945193000157",
    "display" : "CERPO CENTRO REC DE PATOLOGIAS OCULARES LTDA"
  },
  {
    "code" : "14770466000180",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE IGUATU CPSMI"
  },
  {
    "code" : "51131969000132",
    "display" : "TEC LAB ANALISES CLINICAS"
  },
  {
    "code" : "08574460000135",
    "display" : "UNIVERSIDADE ESTADUAL DE PONTA GROSSA"
  },
  {
    "code" : "00750854000195",
    "display" : "ICD INSTITUTO DE COMPLEMENTACAO DIAGNOSTICA SS"
  },
  {
    "code" : "03982106000126",
    "display" : "BARRETO E NEVES LTDA"
  },
  {
    "code" : "00605528000194",
    "display" : "MARIA APARECIDA DE AZEVEDO DE SOUZA"
  },
  {
    "code" : "62574884000145",
    "display" : "SERVICO ASSISTENCIA AO SERVIDOR PUBLICO LTDA"
  },
  {
    "code" : "87306361000572",
    "display" : "SOCIEDADE COOPERATIVA DE SERVICOS DE SAUDE LTDA"
  },
  {
    "code" : "31798457000117",
    "display" : "ASSOCIACAO DE PAIS E AMIGOS DOS EXCEPCIONAIS DE SAO GABRIEL"
  },
  {
    "code" : "95594800000194",
    "display" : "PREFEITURA MUNICIPAL DE ANAHY"
  },
  {
    "code" : "12290612000145",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SANTANA DOS GARROTES"
  },
  {
    "code" : "01613433000185",
    "display" : "SAO FRANCISCO SISTEMAS DE SAUDE SOCIEDADE EMPRESARIAL LTDA"
  },
  {
    "code" : "12473967000170",
    "display" : "F P DA SILVA SERVICOS ODONTOLOGICOS ME"
  },
  {
    "code" : "08899940000761",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE RIO TINTO"
  },
  {
    "code" : "46182648000127",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SANTOS"
  },
  {
    "code" : "03593544000100",
    "display" : "LABORATORIO POLICLINICA VIDA"
  },
  {
    "code" : "11084263000142",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "46223731000105",
    "display" : "PREFEITURA MUNICIPAL DE SARUTAIA"
  },
  {
    "code" : "54916283000145",
    "display" : "CENTRO DE SAUDE III DOBRADA"
  },
  {
    "code" : "26136838000109",
    "display" : "ULTRIMAGEM LTDA FILIAL"
  },
  {
    "code" : "73756850000198",
    "display" : "GASTROSSOM CLINICA DE GASTROENTEROLOGIA E ULTRASSONOGRAFIA"
  },
  {
    "code" : "41968868000167",
    "display" : "CAN CLINICA DE ANGIOLOGIA SC"
  },
  {
    "code" : "47716204000197",
    "display" : "FUNDACAO DE SAUDE DO MUNICIPIO DE AMERICANA"
  },
  {
    "code" : "83073619000153",
    "display" : "LABORATORIO DE ANALISES CLINICAS SEEMANN SS LTDA"
  },
  {
    "code" : "09239394000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MEDIANEIRA"
  },
  {
    "code" : "34049429000195",
    "display" : "CLINICA RADIOLOGICA RENATO E SYLVIO CORTES LTDA"
  },
  {
    "code" : "00976462000149",
    "display" : "COOPERAR SAUDE CPSS LTDA"
  },
  {
    "code" : "57571275000100",
    "display" : "FACULDADE DE MEDICINA ABC"
  },
  {
    "code" : "04394796000165",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "03831402000126",
    "display" : "CAMF PRESTACAO DE SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "45118429000116",
    "display" : "UNIMED DE CATANDUVA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "44943835000150",
    "display" : "CENTRO UNIVERSITARIO CLARETIANO DE BATATAIS"
  },
  {
    "code" : "11367682000191",
    "display" : "PREFEITURA MUNICIPAL DE CARDEAL DA SILVA"
  },
  {
    "code" : "12012166000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MATINHAS"
  },
  {
    "code" : "76006105000110",
    "display" : "LABORATORIO SAO LUCAS DE ANALISES CLINICAS DE CURITIBA LTDA"
  },
  {
    "code" : "45149184000194",
    "display" : "PREFEITURA MUNICIPAL DE PALESTINA"
  },
  {
    "code" : "01664579000150",
    "display" : "COMPANHIA PAULISTA DE IMAGEM SS LTDA"
  },
  {
    "code" : "01211618000163",
    "display" : "CENTRO DE DIAGNOSTICOS COMPLEMENTARES SC LTDA"
  },
  {
    "code" : "87613584000159",
    "display" : "PREFEITURA MUNICIPAL DE IBIRAIARAS"
  },
  {
    "code" : "01306157000102",
    "display" : "CLINICA ODONTOLOGICA MARIA CRISTINA E NEUSA MONICA SC"
  },
  {
    "code" : "82763798000198",
    "display" : "COMUNIDADE EVANGELICA DE RIO DO SUL"
  },
  {
    "code" : "21040696000150",
    "display" : "ASSOCIACAO DE INTEGRACAO SOCIAL DE ITAJUBA"
  },
  {
    "code" : "23274194001433",
    "display" : "FURNAS CENTRAIS ELETRICAS SA"
  },
  {
    "code" : "08739351000120",
    "display" : "PREFEITURA MUNICIPAL DE MONTADAS"
  },
  {
    "code" : "08580649000130",
    "display" : "SIND DOS EMP DO COMERCIO DE C GRANDE"
  },
  {
    "code" : "11162629000154",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE QUEIMADAS"
  },
  {
    "code" : "01634039000123",
    "display" : "SINDICATO DOS EMP DE EMPRESAS DE SEGURANCA E VIGILANCIA DO D"
  },
  {
    "code" : "81076069000109",
    "display" : "UNIMED DE PARANAVAI COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "48721401000167",
    "display" : "UNIMED DE CACAPAVA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "08859629000101",
    "display" : "CLINIMED DAY HOSPITAL LTDA EPP"
  },
  {
    "code" : "03715989000108",
    "display" : "ORTHOS CLINICA DE ORTOPEDIA MEDICINA DESP E REABILITACAO LTD"
  },
  {
    "code" : "24464109000148",
    "display" : "UNIVERSIDADE FEDERAL DE ALAGOAS"
  },
  {
    "code" : "50644053000113",
    "display" : "FUNDACAO ZERBINI"
  },
  {
    "code" : "15222748000106",
    "display" : "SERVICO DE NEUROLOGIA DA BAHIA"
  },
  {
    "code" : "75772400000114",
    "display" : "PREFEITURA MUNICIPAL DE FLORIDA"
  },
  {
    "code" : "76208495000100",
    "display" : "PMDE FORMOSA DO OESTE"
  },
  {
    "code" : "94704277000149",
    "display" : "PREFEITURA MUNICIPAL DE LAGOA DOS TRES CANTOS"
  },
  {
    "code" : "76290683000120",
    "display" : "MUNICIPIO DE SAO JERONIMO DA SERRA"
  },
  {
    "code" : "18489336000125",
    "display" : "SERVICO DE RADIOLOGIA SAO JUDAS TADEU LTDA"
  },
  {
    "code" : "03777341005206",
    "display" : "SESI SERVICO SOCIAL DA INDUSTRIA"
  },
  {
    "code" : "49649239000186",
    "display" : "SERVICOS MEDICOS E CLINICOS DR TAJARA LTDA"
  },
  {
    "code" : "45615309000124",
    "display" : "ISBJP DA SANTA CASA DE MISERICORDIA DE BRAGANCA PAULISTA"
  },
  {
    "code" : "68742782000178",
    "display" : "MEDCOR SERVICOS CARDIOLOGICOS LTDA"
  },
  {
    "code" : "01844103000109",
    "display" : "LABORATORIO SANTA VITORIA LTDA"
  },
  {
    "code" : "44480283012602",
    "display" : "CASULO CENTRO DE DESENVOLVIMENTO E INTEGRACAO SOCIAL DA CR"
  },
  {
    "code" : "44518504000173",
    "display" : "PREFEITURA MUNICIPAL DE LUCIANOPOLIS"
  },
  {
    "code" : "72341266000109",
    "display" : "CENTRO LABOR ANALISES CLINICAS LTDA"
  },
  {
    "code" : "17695040000106",
    "display" : "PREFEITURA MUNICIPAL DE MORRO DA GARCA"
  },
  {
    "code" : "07384407000290",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PACAJUS"
  },
  {
    "code" : "24039073000155",
    "display" : "SECRETARIA DE ESTADO DA SAUDE"
  },
  {
    "code" : "89175541000164",
    "display" : "BRIGADA MILITAR DO ESTADO DO RIO GRANDE DO SUL"
  },
  {
    "code" : "32402414000133",
    "display" : "HOSPITAL METROPOLITANO LTDA"
  },
  {
    "code" : "92787118000120",
    "display" : "HOSPITAL NOSSA SENHORA DA CONCEICAO SA"
  },
  {
    "code" : "11973748000197",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "28523215000106",
    "display" : "UNIVERSIDADE FEDERAL FLUMINENSE"
  },
  {
    "code" : "46374500009060",
    "display" : "NUCLEO DE HEMATOLOGIA E HEMOTERAPIA DIR XV PIRACICABA"
  },
  {
    "code" : "29645322000170",
    "display" : "SINDICATO DOS CONDUTORES DE AUT E VEIC ROD DE ITAPERUNA"
  },
  {
    "code" : "30834196000180",
    "display" : "ASSOCIACAO DE ENSINO SUPERIOR DE NOVA IGUIACU"
  },
  {
    "code" : "73366247000108",
    "display" : "INSTITUTO MISSIONARIO DA DIVINA PROVIDENCIA"
  },
  {
    "code" : "06554059000108",
    "display" : "PM DE ELISEU MARTINS"
  },
  {
    "code" : "06554224000121",
    "display" : "SMS DE BARREIRAS DO PIAUI"
  },
  {
    "code" : "41522327000291",
    "display" : "PM DE LAGOA ALEGRE"
  },
  {
    "code" : "68485325000145",
    "display" : "I B V INSTITUTO DA BOA VISAO LTDA"
  },
  {
    "code" : "09633335000200",
    "display" : "COMANDO DA DECIMA SEGUNDA REGIAO MILITAR"
  },
  {
    "code" : "73547937000155",
    "display" : "HOSPITAL ITAGIBA"
  },
  {
    "code" : "36285484000100",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MIRACEMA"
  },
  {
    "code" : "94877586000382",
    "display" : "UNIVERSIDADE FEDERAL DO RIO GRANDE FURG"
  },
  {
    "code" : "18560547000107",
    "display" : "UNIVERSIDADE FEDERAL DO SUL DA BAHIA"
  },
  {
    "code" : "00394429019120",
    "display" : "COMANDO DA AERONAUTICA"
  },
  {
    "code" : "60453032000174",
    "display" : "UNIVERSIDADE FEDERAL DE SAO PAULO"
  },
  {
    "code" : "92852680000190",
    "display" : "ASSOCIACAO BRASILEIRA CULTURAL E BENEFICENTE"
  },
  {
    "code" : "55233555000256",
    "display" : "CEAPS CENTRO DE ESTUDOS AVANCADOS DE PROMOCAO SOCIAL E AMBI"
  },
  {
    "code" : "08354430000202",
    "display" : "SECRETARIA MUNICIPAL DA SAUDE"
  },
  {
    "code" : "02658214000185",
    "display" : "CLINICA CARDIO E SAUDE LTDA"
  },
  {
    "code" : "17035038000100",
    "display" : "FURLAN FURLAN DIAGNOSTICO E RADIOTERAPIA LTDA EPP"
  },
  {
    "code" : "19557487000136",
    "display" : "CENTRO BARBACENENSE DE ASSIST MEDICA E SOCIAL"
  },
  {
    "code" : "89428734000180",
    "display" : "ASSOCIACAO EDUCACIONAL E CARITATIVA"
  },
  {
    "code" : "05657234000120",
    "display" : "UNIMED DE RONDONIA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "00237362000109",
    "display" : "PREFEITUTA MUNICIPAL DE ANANAS"
  },
  {
    "code" : "11432076000102",
    "display" : "PREFEITURA MUNICIPAL DE CEDRO"
  },
  {
    "code" : "11210107000180",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA IBIAPABA CPSI"
  },
  {
    "code" : "60740719000190",
    "display" : "SANATORINHOS ACAO COMUNITARIA DE SAUDE"
  },
  {
    "code" : "00394452053304",
    "display" : "HOSPITAL DA GUARNICAO DE CRUZ ALTA"
  },
  {
    "code" : "11226130000163",
    "display" : "PREFEITURA DO MUNICIPIO DE BRAGANCA PAULISTA"
  },
  {
    "code" : "01800056000193",
    "display" : "INSTITUTO DE PATOLOGIA CLINICA MATSUSHITA LTDA"
  },
  {
    "code" : "54307053000189",
    "display" : "DIGIRAD SC LTDA"
  },
  {
    "code" : "20200028000180",
    "display" : "SINDICATO DOS TRABALHADORES RURAIS"
  },
  {
    "code" : "01758151000176",
    "display" : "ESF ZONA RURAL"
  },
  {
    "code" : "07608110000260",
    "display" : "ACAO SOCIAL DIOCESANA DE ASSISTENCIA E PROMOCAO"
  },
  {
    "code" : "35855287000116",
    "display" : "ECODOPLLER LABORATORIO DE EXAMES CARDIOLOGICO LTDA"
  },
  {
    "code" : "06242397000104",
    "display" : "ASSOCIACAO BENEFICIENTE DE SAUDE SAO SEBASTIAO"
  },
  {
    "code" : "03604782000166",
    "display" : "HOSPITAL EVANGELICO DR SRA GOLDSBY KING"
  },
  {
    "code" : "75968412000119",
    "display" : "PREFEITURA MUNICIPAL DE CONSELHEIRO MAIRINCK"
  },
  {
    "code" : "49107725000172",
    "display" : "PREFEITURA MUNICIPAL NIPOA"
  },
  {
    "code" : "03816532000190",
    "display" : "COLGATE PALMOLIVE INDUSTRIAL LTDA"
  },
  {
    "code" : "11479205000118",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE SAO JOSE DO BREJO DO CRUZ"
  },
  {
    "code" : "15102288002207",
    "display" : "CONSTRUTORA NORBERTO ODEBRECHT"
  },
  {
    "code" : "00394544000185",
    "display" : "MINISTERIO DA SAUDE"
  },
  {
    "code" : "08619650000121",
    "display" : "DEPARTAMENTO DE VIGILANCIA AMBIENTAL DE PICUI"
  },
  {
    "code" : "36236636000184",
    "display" : "AMACOR SERVICOS MEDICOS E EXAMES COMPLEMENTARES LTDA"
  },
  {
    "code" : "29521671000180",
    "display" : "LABORATORIO FERRARI DE ANALISES CLINICAS E ANATOMOPAT LTDA"
  },
  {
    "code" : "29384740000150",
    "display" : "LABORATORIO DE PATOLOGIA CLINICA PASTEUR LTDA"
  },
  {
    "code" : "27638097000119",
    "display" : "LABORATORIO CELULA DE ANALISES MEDICAS ESPEC LTDA"
  },
  {
    "code" : "13102378000148",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE UMBURANAS"
  },
  {
    "code" : "01110136000117",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE TEOLANDIA"
  },
  {
    "code" : "03112386000626",
    "display" : "AGENCIA NACIONAL DE VIGILANCIA SANITARIA"
  },
  {
    "code" : "03303172000122",
    "display" : "EQUILIBRIO TERAPIA ASSOCIADAS"
  },
  {
    "code" : "05543229000196",
    "display" : "R P DE SOUSA CIA SC LTDA"
  },
  {
    "code" : "31505027000160",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE QUISSAMA"
  },
  {
    "code" : "14812333000120",
    "display" : "ASSOCIACAO DE PROTECAO A MATERNIDADE E A INFANCIA DE MUTUIPE"
  },
  {
    "code" : "32690668000102",
    "display" : "HOSPITAL DA POLICIA MILITAR DE NITEROI"
  },
  {
    "code" : "15180961000100",
    "display" : "LIGA BAIANA CONTRA O CANCER"
  },
  {
    "code" : "87934675000196",
    "display" : "HOSPITAL DA BRIGADA MILITAR DE PORTO ALEGRE"
  },
  {
    "code" : "04074478000117",
    "display" : "UNIDADE HEMATOLOGICA DE SAO PAULO LTDA"
  },
  {
    "code" : "05867094000114",
    "display" : "AMS CLINICA DENTARIA POPULAR LTDA"
  },
  {
    "code" : "04215994000114",
    "display" : "PREFEITURA MUNICIPAL DE QUATRO IRMAOS"
  },
  {
    "code" : "60007648000111",
    "display" : "INSTITUTO ESPIRITA NOSSO LAR"
  },
  {
    "code" : "61589446000198",
    "display" : "CENTRO OFTALMOLOGICO F THOMAZ LTDA"
  },
  {
    "code" : "13056940000144",
    "display" : "SOMED SOCORROS MEDICOS SOCIEDADE SIMPLES LTDA"
  },
  {
    "code" : "12208466000166",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE SOBRAL CPSMS"
  },
  {
    "code" : "01544349000157",
    "display" : "UNIDADE DE DIAGNOSTICO POR IMAGEM"
  },
  {
    "code" : "41057191000105",
    "display" : "CLINICA DERMATOLOGICA EMMANUEL FRANCA LTDA"
  },
  {
    "code" : "31721921000177",
    "display" : "LABORATORIO DE ANALISE CLINICASLABORCLIN"
  },
  {
    "code" : "32491672000133",
    "display" : "FUNDACAO EVANGELICA REGIONAL DE ASSISTENCIA SOCIAL"
  },
  {
    "code" : "08776971000130",
    "display" : "INSTITUTO SANTE"
  },
  {
    "code" : "06746713000185",
    "display" : "FUNDACAO LEANDRO BEZERRA DE MENEZES"
  },
  {
    "code" : "40294225000112",
    "display" : "UNIMED CAMPOS COOPERATIVA TRABALHO MEDICO"
  },
  {
    "code" : "32410037000184",
    "display" : "FUNDACAO EDUCACIONAL SEVERINO SOMBRA"
  },
  {
    "code" : "08948697000139",
    "display" : "PREFEITURA MUNICIPAL DE POMBAL"
  },
  {
    "code" : "10545001000175",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE GOIANA"
  },
  {
    "code" : "03519200000143",
    "display" : "EXAME ANALISES CLINICAS LTDA"
  },
  {
    "code" : "30961882000112",
    "display" : "ASSOCIACAO BENEF DOS FERROV ESTRADA DE FERRO VIT A MINAS"
  },
  {
    "code" : "10437005000130",
    "display" : "FUNDACAO ESTADUAL DE SAUDE"
  },
  {
    "code" : "11379508000169",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PRESIDENTE DUTRA"
  },
  {
    "code" : "11949966000196",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MURICI DOS PORTELAS PI"
  },
  {
    "code" : "40179459000119",
    "display" : "PRO ECHO CARDIODATA SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "02334933000140",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE ALTO DAS VERTENTES"
  },
  {
    "code" : "75621367000121",
    "display" : "CENTRO PAR DIAG ECOG GUIDO A V PEREZ S S LTDA"
  },
  {
    "code" : "02330894000103",
    "display" : "LABORATORIO MERISIO III"
  },
  {
    "code" : "00394544000851",
    "display" : "NUCLEO ESTADUAL DO MINISTERIO DA SAUDE EM MINAS GERAIS"
  },
  {
    "code" : "50985266000109",
    "display" : "FACULDADE DE MEDICINA DE JUNDIAI"
  },
  {
    "code" : "05557848000130",
    "display" : "PONTIFICIO INSTITUTO DAS MISSOES NORTE I"
  },
  {
    "code" : "07588711000178",
    "display" : "CISCN CONSORCIO INTER MUNICIPAL DE SAUDE CENTRO NORTE"
  },
  {
    "code" : "01191654000102",
    "display" : "CENTRO AUDITIVO AUDIUS LTDA"
  },
  {
    "code" : "82548405000123",
    "display" : "SINDICATO DOS TRABALHADORES RURAIS DE TURVO"
  },
  {
    "code" : "34115246000120",
    "display" : "SINDICATO ESTIV E TRAB EM ESTIV MINERIOS RIO DE JANEIRO"
  },
  {
    "code" : "18095554000185",
    "display" : "DEMASP DEPARTAMENTO MUNICIPAL DE SAUDE PUBLICA"
  },
  {
    "code" : "76693076000101",
    "display" : "FUNDACAO ECUMENICA DE PROTECAO AO EXCEPCIONAL"
  },
  {
    "code" : "48329056000110",
    "display" : "LABORATORIO DE PATOLOGIA CLINICA ITAPETININGA SC LTDA"
  },
  {
    "code" : "58475039000145",
    "display" : "CYTOLAB LAB DE ANAT PATOL CITOL DIAG E ANAL CLINICAS"
  },
  {
    "code" : "01869566000117",
    "display" : "SECRETARIA DE SEGURANCA PUBLICA E DEFESA SOCIAL"
  },
  {
    "code" : "13179412000182",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIAO DE CANINDE"
  },
  {
    "code" : "48209233000125",
    "display" : "IRMANDADE DA SANTA CASA DE MISERICORDIA DE GARCA"
  },
  {
    "code" : "63678320000115",
    "display" : "FUNDACAO HOSPITALAR DE HEMATOLOGIA E HEMOTERAPIA DO AMAZONAS"
  },
  {
    "code" : "01452134000106",
    "display" : "POLICLINICA POA LTDA"
  },
  {
    "code" : "01958301000195",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DO CURIMATAU E SERIDO PB"
  },
  {
    "code" : "07306549000158",
    "display" : "CONSORCIO MULTIFINALITARIO DO BAIXO JEQUITINHONHA"
  },
  {
    "code" : "00394429001425",
    "display" : "COMANDO DA AERONAUTICA"
  },
  {
    "code" : "33390921000167",
    "display" : "POLICIA CIVIL DA BAHIA"
  },
  {
    "code" : "06553564014600",
    "display" : "PIAUI SECRETARIA DE SAUDE"
  },
  {
    "code" : "12049775000130",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE GURUPA"
  },
  {
    "code" : "04860011000100",
    "display" : "SINDICATO TRABR DE PRIMAVERA"
  },
  {
    "code" : "03779012000154",
    "display" : "SERVICO SOCIAL DO COMERCIO SESC"
  },
  {
    "code" : "09263750000120",
    "display" : "PREFEITURA MUNICIPAL DE CIANORTE"
  },
  {
    "code" : "29261211000160",
    "display" : "SOUL SOCIEDADE DE ORIENTACAO EM ULTRASONOGRAFIA LTDA"
  },
  {
    "code" : "67170621000194",
    "display" : "JUNDIMAGEM CENTRO INTEGRADO DE DIAGNOSTICO LTDA"
  },
  {
    "code" : "09122934000170",
    "display" : "BW MEDICA SERVICOS HOSPITALARES LTDA"
  },
  {
    "code" : "17806696000140",
    "display" : "FUNDACAO CULTURAL DE ARAXA"
  },
  {
    "code" : "00081876000100",
    "display" : "CLINICA DE OFTALMO DIAGNOSTICO LTDA"
  },
  {
    "code" : "13222773000164",
    "display" : "APMI DE CASTRO ALVES"
  },
  {
    "code" : "44044675000108",
    "display" : "IDR INSTITUTO DE DOENCAS RENAIS LTDA"
  },
  {
    "code" : "13420617000108",
    "display" : "GEM ASSISTENCIA MEDICA ESPECIALIZADA SS LTDA"
  },
  {
    "code" : "14483762000109",
    "display" : "ASSOSIACAO BRASILEIRA DE CARIDADE"
  },
  {
    "code" : "11235617000102",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE NORDESTINA"
  },
  {
    "code" : "28176998000107",
    "display" : "SECRETARIA DE ESTADO DE DEFESA CIVIL"
  },
  {
    "code" : "07165026000139",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MACAPARANA"
  },
  {
    "code" : "13466928000108",
    "display" : "SANTA IZABEL HOSPITAIS"
  },
  {
    "code" : "03741076000166",
    "display" : "MESTRIA SERVICOS MEDICOS SS"
  },
  {
    "code" : "02397830000120",
    "display" : "CONVENIO ODONTO NEWS"
  },
  {
    "code" : "10585650000108",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE JOAO NEIVA"
  },
  {
    "code" : "17953217000119",
    "display" : "CENTRO SOC DE EDUC SAUDE E A A M DE CARRANCAS"
  },
  {
    "code" : "36756427000161",
    "display" : "ANANKE CENTRO DE ATENCAO E SAUDE MENTAL LTDA"
  },
  {
    "code" : "56893209000186",
    "display" : "FUNDACAO WALDEMAR BARNSLEY PESSOA"
  },
  {
    "code" : "81648859000103",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE E SANEAMENTO DE BITURUNA"
  },
  {
    "code" : "34868257000181",
    "display" : "UNIFAP"
  },
  {
    "code" : "48031918002844",
    "display" : "UNIVERSIDADE ESTADUAL JULIO DE MESQUITA FILHO UNESP BAURU"
  },
  {
    "code" : "48031918001287",
    "display" : "UNIVERSIDADE ESTADUAL PAULISTA JULIO DE MESQUITA FILHO"
  },
  {
    "code" : "51619906000120",
    "display" : "CENTRO DE PREVENCAO E REABILITACAO DA DEFICIENCIA DA VISAO"
  },
  {
    "code" : "01311508000173",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DO VALE DO RIO DOCE"
  },
  {
    "code" : "02536386000186",
    "display" : "RENACOR SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "10623246000173",
    "display" : "PHARMA SERVICOS FARMACEUTICOS"
  },
  {
    "code" : "37623352000103",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "97395529000193",
    "display" : "CENTRO ASSISTENCIAL MADRE RUBATTO"
  },
  {
    "code" : "01957226000148",
    "display" : "CENTRO DE ANALISES CLINICAS DE PORTO VELHO LTDA"
  },
  {
    "code" : "06182145000137",
    "display" : "LABORATORIO LABORANALISE LDTA"
  },
  {
    "code" : "05308300000156",
    "display" : "SAUDE SERVICOS DE TRANSPORTES MEDICOS LTDA"
  },
  {
    "code" : "08770595000176",
    "display" : "HUMMEL FILHO E HUMMEL LTDA"
  },
  {
    "code" : "09570295000106",
    "display" : "COMANDO DA 5A BRIGADA DE CAVALARIA BLINDADA"
  },
  {
    "code" : "75517151000625",
    "display" : "ASSOCIACAO PARANAENSE DE ENSINO E CULTURA"
  },
  {
    "code" : "10237639000149",
    "display" : "DENISE ZANELLATO CIA LTDA"
  },
  {
    "code" : "05415942000154",
    "display" : "ROSSINI ASSISTENCIA ODONTOLOGICA SS LTDA ME"
  },
  {
    "code" : "59603977000146",
    "display" : "FARMACIA NOSSA SENHORA DO ROSARIO LTDA"
  },
  {
    "code" : "06144213000173",
    "display" : "SAO LUCAS SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "04956153000168",
    "display" : "CISAMUSEP CRS MARINGA"
  },
  {
    "code" : "15113103000135",
    "display" : "REAL SOCIEDADE ESPANHOLA DE BENEFICENCIA RSEB"
  },
  {
    "code" : "15001895000237",
    "display" : "LABORATORIO MORTEAN DE ANALISES CLINICAS"
  },
  {
    "code" : "33638099000100",
    "display" : "CORPO DE BOMBEIROS MILITAR"
  },
  {
    "code" : "17710115000172",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PESCARIA BRAVA SC"
  },
  {
    "code" : "80447063000120",
    "display" : "FREITAG WEINCARTNER LABORATORIOS LTDA"
  },
  {
    "code" : "03219494000198",
    "display" : "IPTAN INSTITUTO DE ENSINO SUPERIOR PRESIDENTE TANCREDO DE"
  },
  {
    "code" : "01465988000127",
    "display" : "FUNDACAO INTEGRADA MUNICIPAL DE ENSINO SUPERIOR"
  },
  {
    "code" : "15461510000648",
    "display" : "FUNDACAO UNIVERSIDADE FEDERAL DE MATO GROSSO DO SUL"
  },
  {
    "code" : "02941990000198",
    "display" : "ITPAC INSTITUTO TOCANTINENSE PRESIDENTE ANTONIO CARLOS S A"
  },
  {
    "code" : "16887673000145",
    "display" : "CENTRO GAUCHO DE MEDICINA OCUPACIONAL LTDA"
  },
  {
    "code" : "04355560000110",
    "display" : "MULTICLIN SS LTDA"
  },
  {
    "code" : "29181823000142",
    "display" : "SINDICATO DOS TRABALHADORES RURAIS DE VASSOURAS"
  },
  {
    "code" : "10930451000181",
    "display" : "CASA DE SAUDE E MATERNIDADE SANTA HELENA LTDA"
  },
  {
    "code" : "13650275000112",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE DUARTINA"
  },
  {
    "code" : "88630413000109",
    "display" : "UNIAO BRASILEIRA DE EDUCACAO E ASSISTENCIA"
  },
  {
    "code" : "07320965000100",
    "display" : "LABORATORIO R F VASCONCELOS LTDA EPP"
  },
  {
    "code" : "11245802000269",
    "display" : "TOME ENGENHARIA S A"
  },
  {
    "code" : "05512809000116",
    "display" : "HS SERVICOS DE SAUDE LTDA"
  },
  {
    "code" : "00861902000112",
    "display" : "CEN CLIN CIR E ANES P DIAG E TRAT DOS DIST DO APAR DIGE LTDA"
  },
  {
    "code" : "92779529000173",
    "display" : "FLEURY S A"
  },
  {
    "code" : "04637186000145",
    "display" : "CLINICA ODONTOLOGICA GABETTA LTDA EPP"
  },
  {
    "code" : "01046691000127",
    "display" : "CENTRO DE DIAGNOSTICOS ANATOMO PATOLOGICOS LTDA"
  },
  {
    "code" : "00394429005331",
    "display" : "HOSPITAL ESCOLA DE ESPECIALIDADES DE AERONAUTICA"
  },
  {
    "code" : "01473781000102",
    "display" : "PORTO SEGURO SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "00424386000169",
    "display" : "FUNDACAO HOSPITALAR DO MUNICIPIO DE WENCESLAU GUIMARAES"
  },
  {
    "code" : "04228734000183",
    "display" : "FUNDACAO SERVICOS DE SAUDE DE MATO GROSSO DO SUL SAUDE MS"
  },
  {
    "code" : "51838225000152",
    "display" : "LABORATORIO DE PATOLOGIA S S LTDA"
  },
  {
    "code" : "07542011000142",
    "display" : "LAACLIN DIAGNOSTICO LAB LTDA FILIAL 1"
  },
  {
    "code" : "49955719000175",
    "display" : "SERVICO DE SAUDE DE SAO VICENTE"
  },
  {
    "code" : "10550470000182",
    "display" : "CLINICA DR EDUARDO LOPES LTDA ME"
  },
  {
    "code" : "11244544000115",
    "display" : "CANEDO E CURTY CLINICA OFTALMOLOGICA LTDA"
  },
  {
    "code" : "11208239000178",
    "display" : "ACADEMIDA SAUDE DE AMARALINA"
  },
  {
    "code" : "11282287000106",
    "display" : "ONG ARGEU SODRE DE ASSIS ASA"
  },
  {
    "code" : "13044206000165",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICRORREGIONAL DE ICO"
  },
  {
    "code" : "13328683000152",
    "display" : "CONSORCIO PUBLICO DE SAUDE DA MICROREGIAO DE LIM DO NORTE"
  },
  {
    "code" : "11331128000154",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE WANDERLEY"
  },
  {
    "code" : "48031918001953",
    "display" : "CENTRO DE SAUDE ESCOLA DE BOTUCATU"
  },
  {
    "code" : "12237028000126",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "12566342000152",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PLACAS"
  },
  {
    "code" : "00636975000100",
    "display" : "SAO DOMINGOS SAUDE ASSISTENCIA MEDICA LTDA"
  },
  {
    "code" : "16415598000110",
    "display" : "UNIMED DO SUDOESTE COOPERATIVA DE TRABALHO MEDICO LTDA"
  },
  {
    "code" : "74244062000185",
    "display" : "UNIMED DO GUARUJA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "08566440000112",
    "display" : "UNIMED MOSSORO COOPERATIVA DE TRABALHOS MEDICOS"
  },
  {
    "code" : "01669684000181",
    "display" : "BIOLACLIN LABORATORIO DE ANALISES CLINICAS"
  },
  {
    "code" : "34792077000163",
    "display" : "UNIVERSIDADE FEDERAL DE RORAIMA"
  },
  {
    "code" : "07511715000158",
    "display" : "SERVICO ODONTOLOGIA INTEGRADO LTDA"
  },
  {
    "code" : "90221565000191",
    "display" : "PREFEITURA MUNICIPAL DE MONTAURI"
  },
  {
    "code" : "28645075000149",
    "display" : "INSTITUTO DE PROTECAO E ASSISTENCIA A CRIANCA IPAC"
  },
  {
    "code" : "12658530000100",
    "display" : "FUNDACAO TERRA"
  },
  {
    "code" : "12744741000166",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE CANAVIEIRAS"
  },
  {
    "code" : "06554117000284",
    "display" : "MUNICIPIO DE LANDRI SALES"
  },
  {
    "code" : "06174495000151",
    "display" : "FABIANO ELIAS LAMB CIA LTDA"
  },
  {
    "code" : "03575238004392",
    "display" : "CONSULTORIO ODONTOLOGIC SESC"
  },
  {
    "code" : "89035976000103",
    "display" : "SNDICATO DOS TRABALHADORES RURAIS DE FREDERICO WESTPHALEN"
  },
  {
    "code" : "10831179000182",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MEDEIROS NETO"
  },
  {
    "code" : "08030898000152",
    "display" : "DLR ENGENHARIA E CONSULTORIA LTDA EPP"
  },
  {
    "code" : "00079634000181",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DOS MUNICIPIOS DA MICROREG"
  },
  {
    "code" : "44593523000245",
    "display" : "CENTROLAB DIAGNOSTICO CLINICO SC LTDA"
  },
  {
    "code" : "08873004000196",
    "display" : "INSTITUTO GAUCHO DE CIRURGIA DA COLUNA VERTEBRAL"
  },
  {
    "code" : "85431047000162",
    "display" : "CLINICA PLENUS LTDA"
  },
  {
    "code" : "04966545000108",
    "display" : "BENEFICENCIA NIPOBRASILEIRA DA AMAZONIA"
  },
  {
    "code" : "11372925000180",
    "display" : "PREFEITURA MUNICIPAL DE ALMERIM"
  },
  {
    "code" : "04875100000112",
    "display" : "SINDICATO RURAL DE BREVES"
  },
  {
    "code" : "06189991000189",
    "display" : "ENFEMED COMERCIO E SERVCOS LTDA"
  },
  {
    "code" : "20639306000108",
    "display" : "PRESIDIO SEMIABERTO DE JI PARANA"
  },
  {
    "code" : "04677722000136",
    "display" : "PAULISTA SAUDE S A"
  },
  {
    "code" : "10709133000195",
    "display" : "CLINICA DR DRAUZIO JOSE DE OLIVEIRA FILHO LTDA"
  },
  {
    "code" : "01612844000156",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE SALTINHO"
  },
  {
    "code" : "29138310000159",
    "display" : "SECRETARIA MUNICIPAL DE ACAO SOCIAL"
  },
  {
    "code" : "45115912000147",
    "display" : "PREFEITURA MUNICIPAL DE MACEDONIA"
  },
  {
    "code" : "10248365000193",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE PARACURU"
  },
  {
    "code" : "01189836000149",
    "display" : "COMUNIDADE DE SAUDE DESENVOLVIMENTO E EDUCACAO"
  },
  {
    "code" : "63247332000195",
    "display" : "HOSPITAL MATERNIDADE SAO BERNARDO LTDA"
  },
  {
    "code" : "33789850000170",
    "display" : "CONGREGACAO DAS SERVAS DE MARIA REPARADORAS"
  },
  {
    "code" : "24416174000106",
    "display" : "UNIVERSIDADE FEDERAL RURAL DE PERNAMBUCO"
  },
  {
    "code" : "01885489000199",
    "display" : "SMS DE JERUMENHA"
  },
  {
    "code" : "41522236000175",
    "display" : "PM DE BRASILEIRA"
  },
  {
    "code" : "11161074000126",
    "display" : "PREFEITURA MUNICIPAL DE TERENOS"
  },
  {
    "code" : "45361425000679",
    "display" : "TECUMSEH DO BRASIL LTDA"
  },
  {
    "code" : "03501566000276",
    "display" : "PREFEITURA MUNICIPAL DE ROCHEDO"
  },
  {
    "code" : "07244591000191",
    "display" : "HOSPITAL E MATERNIDADE SANTA CATARINA LTDA"
  },
  {
    "code" : "03509421000130",
    "display" : "CLIOM CLINICA DE OLHOS MARCIA NOGUEIRA S S LTDA"
  },
  {
    "code" : "25646761000146",
    "display" : "CLIMEPE TOTAL LTDA"
  },
  {
    "code" : "08025860000191",
    "display" : "CLINICA MEDICA DR MARCELO BERGAMASCHI LTDA"
  },
  {
    "code" : "45534542000182",
    "display" : "VINCO VIACAO NOIVACOLINENSE LTDA"
  },
  {
    "code" : "03803317000154",
    "display" : "SERVICO SOCIAL DA INDUSTRIA DEPARTAMENTO REGIONAL DO DF"
  },
  {
    "code" : "01856379000107",
    "display" : "PROCLIN ASSISTENCIA ODONTOLOGICA LTDA"
  },
  {
    "code" : "00080809000170",
    "display" : "INSTITUTO DE ANALISES CLINICAS BANGU LTDA"
  },
  {
    "code" : "39060819000180",
    "display" : "OTO GRUPO LTDA"
  },
  {
    "code" : "00307129000147",
    "display" : "FUNDACAO ASSISTENCIAL DE MUCURICI"
  },
  {
    "code" : "04994771000100",
    "display" : "CORPO DE BOMBEIROS MILITAR DO RIO GRANDE DO NORTE"
  },
  {
    "code" : "01728688000193",
    "display" : "MED LAR INTERNACOES DOMICILIARES LTDA"
  },
  {
    "code" : "49455108000168",
    "display" : "CENTRO ESPIRITA APOSTOLOS DO BEM"
  },
  {
    "code" : "65732836000126",
    "display" : "UNIMED DE BIRIGUI COOPERATIVA TRABALHO MEDICO"
  },
  {
    "code" : "92238138000141",
    "display" : "PASTORAL DE AUXILIO COMUNITARIO AO TOXICOMANO PACTO"
  },
  {
    "code" : "07979141000147",
    "display" : "ISOP INSTITUTO DE SAUDE OCULAR DE PALMS S S"
  },
  {
    "code" : "15168438000150",
    "display" : "CLINICA ORTO PEDIA E RAUMATOLOGIA SA"
  },
  {
    "code" : "03712192000157",
    "display" : "CLINICA CARDIOLOGICA MARCOS VINICIUS PAPA SC LTDA"
  },
  {
    "code" : "01207056000184",
    "display" : "UNINGA UNIDADE DE ENSINO SUPERIOR INGA LTDA"
  },
  {
    "code" : "01769239000193",
    "display" : "SAMEC SERVICOS DE ASSISTENCIA MED E EXAMES COMP LTDA"
  },
  {
    "code" : "05920302000100",
    "display" : "GRACIELA BERTOLDI CIA LTDA"
  },
  {
    "code" : "06145831000138",
    "display" : "POLICLINICA DE TAUA"
  },
  {
    "code" : "12461113000173",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BELEM DO BREJO DO CRUZ"
  },
  {
    "code" : "11174552000132",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ITAPORANGA"
  },
  {
    "code" : "36367258000178",
    "display" : "CEDOES CENTRO DE DIAGNOSTICO E PESQUISA DA OSTEOPOROSE DO"
  },
  {
    "code" : "40814600000108",
    "display" : "UNIDADE DE TRAUMATOLOGIA DE BOA VIAGEM LTDA"
  },
  {
    "code" : "01368232000160",
    "display" : "CASA DA CARIDADE DOM ORIONE DE ARAGUAINA"
  },
  {
    "code" : "13625707000135",
    "display" : "RVS SERVICOS MEDICOS LTDA"
  },
  {
    "code" : "05481868000174",
    "display" : "R V BRAZAO LTDA"
  },
  {
    "code" : "11891253000119",
    "display" : "V SOUSA ARAUJO LABORATORIO ME"
  },
  {
    "code" : "85510030000109",
    "display" : "CLINICA PSICOLOGICA E PSIQUIATRICA OMEGA EPP"
  },
  {
    "code" : "11347540000162",
    "display" : "LABORATORIO DE DIAGNOSTICO E PESQUISA UNIDADE A PELE LTDA"
  },
  {
    "code" : "11368512000121",
    "display" : "FUNDO MUNICIAPL DE SAPEACU"
  },
  {
    "code" : "05437810000123",
    "display" : "ORTOMASTER CLINICA ODONTOLOGICA LTDA"
  },
  {
    "code" : "11135974000107",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE JAGUARARI"
  },
  {
    "code" : "13620943000169",
    "display" : "INSTITUTO DE RADIOLOGIA DE FEIRA DE SANTANA LTDA"
  },
  {
    "code" : "00389419000187",
    "display" : "ANCL LABORATORIO DE ANALISES CLINICAS LTDA"
  },
  {
    "code" : "16435752000115",
    "display" : "CLAC CENTRO LABORATORIO DE ANALISES CLINICA SC LTDA"
  },
  {
    "code" : "02314833000152",
    "display" : "CLINICA DR UBIRATAN OLIVEIRA LTDA"
  },
  {
    "code" : "10635424000186",
    "display" : "INSTITUTO FEDERAL DE EDUCACAO CIENCIA E TECNOLOGIA CATARINEN"
  },
  {
    "code" : "86948247000150",
    "display" : "CENTRO DE NEUROCIRURGIA DO RIO DE JANEIRO LTDA"
  },
  {
    "code" : "00065557000100",
    "display" : "CIMENTOS TOCANTINS SA"
  },
  {
    "code" : "11332874000162",
    "display" : "FMS FUNDO MUNICIPAL DE SAUDE CIDADE OCIDENTAL"
  },
  {
    "code" : "11803371000128",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE BONITO MS"
  },
  {
    "code" : "43293604000186",
    "display" : "SANTA HELENA ASSISTENCIA MEDICA SA"
  },
  {
    "code" : "49460108000156",
    "display" : "MEDICLINICA ANHANGUERA SC LTDA"
  },
  {
    "code" : "05868278000107",
    "display" : "UNIMED DE FORTALEZA COOPERATIVA DE TRABALHO MEDICO LTDA"
  },
  {
    "code" : "44663631000166",
    "display" : "UNIMED DE RIO CLARO SP COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "11360884000101",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE TIMBAUBA"
  },
  {
    "code" : "06554430001537",
    "display" : "SMS PARNAIBA"
  },
  {
    "code" : "18151467000106",
    "display" : "CONSORCIO PUBLICO INTERMUNICIPAL DE SAUDE DO TRIANGULO MINEI"
  },
  {
    "code" : "50016039000175",
    "display" : "FUNDACAO JOAO PAULO II"
  },
  {
    "code" : "00553597000100",
    "display" : "CGL SERVICOS MEDICOS HOSPITALARES LTDA"
  },
  {
    "code" : "53712303000101",
    "display" : "CNH CENTRO DE NEFROLOGIA E HIPERTENSAO SC LTDA"
  },
  {
    "code" : "49329071000121",
    "display" : "LABORATORIO DE ANALISES CLINICAS LISTER LTDA"
  },
  {
    "code" : "44295624000159",
    "display" : "INSTITUTO DE RADIOLOGIA DR JOSE MACHADO TEIXEIRA SC LTDA"
  },
  {
    "code" : "04458508000199",
    "display" : "LABORATORIO VENTURA LTDA EPP"
  },
  {
    "code" : "32836934000154",
    "display" : "KLECIUS MONTEIRO DA CRUZ LIMA CIA LTDA"
  },
  {
    "code" : "11306864000152",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE MUNDO NOVO"
  },
  {
    "code" : "13097050001071",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE ESTANCIA"
  },
  {
    "code" : "10952292000116",
    "display" : "FUNDO MUNICIPAL DE SAUDE"
  },
  {
    "code" : "28700530003500",
    "display" : "INSTITUTO MARIA SCHMITT DE DESENVOLVIMENTO DE ENSINO ASSIST"
  },
  {
    "code" : "58170473000117",
    "display" : "ABC COR S S LTDA"
  },
  {
    "code" : "11453571000106",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PALMAS DE MONTE ALTO"
  },
  {
    "code" : "08778268004310",
    "display" : "FUNDACAO DE SAUDE DO ESTADO DA PARAIBA"
  },
  {
    "code" : "16650756000116",
    "display" : "CASA DE CARIDADE DE ALFENAS NSPSOCORRO"
  },
  {
    "code" : "53719522000104",
    "display" : "CONSULTORIO MEDICOINFANTIL DOM PEDRO II LTDA"
  },
  {
    "code" : "11243801000102",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE ERICO CARDOSO"
  },
  {
    "code" : "06231312000192",
    "display" : "CORPO DE BOMBEIROS"
  },
  {
    "code" : "02578847000183",
    "display" : "DENSIQUALITY DENSITOMETRIA OSSEA LTDA"
  },
  {
    "code" : "12356879000198",
    "display" : "PREFEITURA MUNICIPAL DE PALMEIRA DOS INDIOS"
  },
  {
    "code" : "00236013000164",
    "display" : "CEDIATRON CENTRO DE DIAGNOSTICO E TRATAMENTO ONCOLOGICO LTDA"
  },
  {
    "code" : "06928726000175",
    "display" : "NEW AIR LIFE CLINICA DE ALERGIA E DOENCAS RESPIRATORIAS LTDA"
  },
  {
    "code" : "34318535000127",
    "display" : "MEDIMAGEM SERVICOS MEDICOS RADIOLOGICOS LTDA"
  },
  {
    "code" : "77293355000140",
    "display" : "APAE ASSOCIACAO DE PAIS E AMIGOS DOS EXCEPCIONAIS"
  },
  {
    "code" : "11840546000177",
    "display" : "PREFEITURA MUNICIPAL DE LAGES"
  },
  {
    "code" : "07422353000129",
    "display" : "FUNDACAO RADIO E TELEVISAO DEP HUMBERTO REIS DA SILVEIRA"
  },
  {
    "code" : "74077710000156",
    "display" : "ASSOCIACAO MARIA MAE DA VIDA"
  },
  {
    "code" : "01197487000107",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE CINSC"
  },
  {
    "code" : "10511002000107",
    "display" : "PREFEITURA MUNICIPAL DE SENADOR JOSE PORFIRIO"
  },
  {
    "code" : "02873736000108",
    "display" : "PAULO KELLER CLINICA UROLOGICA SC LTDA"
  },
  {
    "code" : "10839115000128",
    "display" : "FUNDO MUNICIPAL DE SAUDE DE PETROLINA DE GOIAS"
  },
  {
    "code" : "30594972000112",
    "display" : "REPRO LABORATORIO CLINICO EM REPRODUCAO HMANA LTDA"
  },
  {
    "code" : "96216841000886",
    "display" : "FUNDACAO REGIONAL INTEGRADA"
  },
  {
    "code" : "03219233000178",
    "display" : "POLICIA MILITAR DO ESTADO DE MS"
  },
  {
    "code" : "17444779000137",
    "display" : "INSTITUTO DE PREVIDENCIA DOS SERVIDORES MILITARES DE MG"
  },
  {
    "code" : "20054326000109",
    "display" : "FUNDACAO DE ENSINO E PESQUISA DE UBERABA"
  },
  {
    "code" : "13166456000178",
    "display" : "FUNDACAO DE APOIO A UNIVERSIDADE MUNICIPAL DE SAO CAETANO DO"
  },
  {
    "code" : "19843929001930",
    "display" : "FUNDACAO HOSPITALAR DO ESTADO DE MINAS GERAIS"
  },
  {
    "code" : "95606380000119",
    "display" : "SOC CARIT E LIT SAO FRANCISCO DE ASSIS ZONA NORTE"
  },
  {
    "code" : "35830868000101",
    "display" : "UNIMED DE MACAE COOPERATIVA DE ASSISTENCIA A SAUDE"
  },
  {
    "code" : "17146846000137",
    "display" : "PESSOAL SAUDE PLANOS DE ASSISTENCIA MEDICA LTDA"
  },
  {
    "code" : "08885100000235",
    "display" : "UNIVERSIDADE ESTADUAL DO NORTE DO PARANA"
  },
  {
    "code" : "31692289000180",
    "display" : "FUNDACAO UNIVERSIDADE ABERTA DA TERCEIRA IDADE FUNATI"
  },
  {
    "code" : "63608947000108",
    "display" : "CASA MILITAR DO ESTADO DO ACRE"
  },
  {
    "code" : "10626896000334",
    "display" : "INSTITUTO FEDERAL DE EDUCACAO CIENCIA E TECNOLOGIA DE MINAS"
  },
  {
    "code" : "28610005000155",
    "display" : "CORPO DE BOMBEIROS MILITAR DO ESTADO DO RIO GRANDE DO SUL"
  },
  {
    "code" : "54375647000127",
    "display" : "DROGAL FARMACEUTICA LTDA"
  },
  {
    "code" : "14045546000173",
    "display" : "UNIVERSIDADE ESTADUAL DE FEIRA DE SANTANA"
  },
  {
    "code" : "92665611000177",
    "display" : "DIMED S A DISTRIBUIDORA DE MEDICAMENTOS"
  },
  {
    "code" : "14112023000100",
    "display" : "UNIMED SUL DO PARA COOPERATIVA DE TRABALHO MEDICO"
  },
  {
    "code" : "32683691000161",
    "display" : "GABRIELLE CAVENAGHI DA SILVA"
  },
  {
    "code" : "55412772000122",
    "display" : "SECRETARIA MUNICIPAL DE SAUDE DE DUQUE DE CAXIAS"
  },
  {
    "code" : "51174001000193",
    "display" : "TRIBUNAL DE JUSTICA DO ESTADO DE SAO PAULO"
  },
  {
    "code" : "28216358000175",
    "display" : "LABCENTER DIAGNOSTICOS INTEGRADOS LTDA"
  },
  {
    "code" : "00853908000148",
    "display" : "CONSORCIO INTERM DE SAUDE DA MICRO REG DO VALE DO ACO"
  },
  {
    "code" : "78680337000699",
    "display" : "UNIVERSIDADE ESTADUAL DO OESTE DO PARANA"
  },
  {
    "code" : "05802877000110",
    "display" : "INSTITUICAO DE COOPERACAO INTERMUNICIPAL DO MEDIO PARAOPEBA"
  },
  {
    "code" : "06070075000125",
    "display" : "CONSORCIO DE DESENVOLVIMENTO E VALORIZACAO DE MUNICIPIOS C"
  },
  {
    "code" : "17453895000112",
    "display" : "CLIDEC CLINICA DENTARIA ESPECIALIZADA CURA DARS LTDA"
  },
  {
    "code" : "17178203000175",
    "display" : "FUNDACAO EDUCACIONAL LUCAS MACHADO FELUMA"
  },
  {
    "code" : "00773222000147",
    "display" : "CONSORCIO INTERMUNICIPAL DE SAUDE DO CENTRO NORDESTE"
  },
  {
    "code" : "92959006000109",
    "display" : "ASSOCIACAO ANTONIO VIEIRA"
  },
  {
    "code" : "58673892000171",
    "display" : "MUNICIPIO DE BOA ESPERANCA DO NORTE"
  },
  {
    "code" : "13927801000300",
    "display" : "MUNICIPIO DE SALVADOR"
  },
  {
    "code" : "23105592000101",
    "display" : "SAMU 192 PADUA USB"
  },
  {
    "code" : "05487631001687",
    "display" : "SECRETARIA DO ESTADO DE DEFESA SOCIAL DE MINAS GERAIS"
  },
  {
    "code" : "05220250000150",
    "display" : "INSTITUTO DE SAUDE PLENUS ISP"
  },
  {
    "code" : "24134488003557",
    "display" : "UNIVERSIDADE FEDERAL DE PERNAMBUCO"
  },
  {
    "code" : "08730095000100",
    "display" : "SECRETARIA DE ESTADO DA SEGURANCA E DA DEFESA SOCIAL"
  },
  {
    "code" : "23875538000145",
    "display" : "LSL LABORATORIO DE ANALISES CLINICAS LTDA"
  },
  {
    "code" : "32839901000168",
    "display" : "GRUPO FUTURO GESTAO DE SAUDE"
  }]
}

```
