[![TEI P5](https://img.shields.io/badge/TEI-P5-blue.svg)](https://tei-c.org/) [![18th Century](https://img.shields.io/badge/18th-century-purple.svg)](https://en.wikipedia.org/wiki/18th_century) [![Language: Latin](https://img.shields.io/badge/Language-Latin-yellow.svg)](https://en.wikipedia.org/wiki/Latin) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23290892.svg)](https://doi.org/10.5281/zenodo.23290892)


# Commentarii Academiae Scientiarum Imperialis Petropolitanae: Editio Digitalis

Электронное научное издание «Записки Императорской Санкт-Петербургской академии наук: Цифровое издание».

![cover](images/index.jpeg)

## О проекте

*Commentarii Academiae Scientiarum Imperialis Petropolitanae* — научный журнал, издававшийся Императорской Санкт-Петербургской академией наук с 1728 года. В журнале публиковались статьи по математике, физике, астрономии, анатомии, естественной истории, истории и т. п.

Настоящее электронное издание представляет собой цифровую публикацию томов журнала. В издание включаются **только тексты на латинском языке**; статьи на других языках (немецком, французском и др.) в издание не входят.

Тексты транскрибированы, исправлены от ошибок OCR, размечены в формате TEI P5 и снабжены метаданными, пригодными для машинной обработки и научного цитирования.

## Источники

Сканы томов взяты из открытых цифровых коллекций:

- **Internet Archive** — основной источник PDF-файлов (например, [Том I](https://archive.org/download/commentariiacade01impe/commentariiacade01impe_bw.pdf)).
- **British Museum (Natural History), Лондон** — экземпляр, с которого сделан скан Тома I.

Каждый том в издании снабжён ссылкой на источник в `<sourceDesc>`.

## Принципы транскрипции

- Ошибки OCR исправлены; исправления не отмечаются в тексте, но оригинальные написания могут быть восстановлены по сканам.
- Лигатуры (например, `CIƆ IƆ` для дат, `æ`, `œ`) раскрыты в тексте.
- Разночтения и спорные места документируются в `<note>`.

## Формат и стандарты

- **TEI P5** (Text Encoding Initiative) — основной формат разметки.
- Каждый документ — автономный `<TEI>`-файл с собственным `<teiHeader>`.
- Контейнеры `commentarii.xml` и `tomus1.xml` связывают документы через **XInclude**.
- Кодировка — **UTF-8**.
- Метаданные включают автора, название, источник, язык, лицензию и сведения об издателе.

---

## Состав издания

### Том I (1728)

**Начальные материалы:**

- [Титульный лист](https://nevmenandr.github.io/commentarii/articles/tomus1/tomus1_titulus.html)
- [Посвящение Петру II](https://nevmenandr.github.io/commentarii/articles/tomus1/tomus1_dedicatio.html) (Христиан Гольдбах)
- [Предисловие](https://nevmenandr.github.io/commentarii/articles/tomus1/tomus1_praefatio.html) (Христиан Гольдбах)
- [Оглавление тома](https://nevmenandr.github.io/commentarii/articles/tomus1/tomus1_index.html) (*Index Commentariorum*)

**Classis Prima continens Mathematica:**

1. Якоб Герман. [О мере сил тел](https://nevmenandr.github.io/commentarii/articles/tomus1/hermann_de_mensura_virium.html) (*De Mensura virium Corporum*) — с. 1–42
2. Георг Бернхард Бюльфингер. [О силах, присущих движущемуся телу, и их мере](https://nevmenandr.github.io/commentarii/articles/tomus1/bulfinger_de_viribus_corpori_moto.html) (*De Viribus corpori moto insitis et illarum Mensura*) — с. 43–120
3. Николай Бернулли. [О движении тел от удара](https://nevmenandr.github.io/commentarii/articles/tomus1/bernoulli_de_motu_corporum_ex_percussione.html) (*De Motu corporum ex percussione*) — с. 121–126
4. Даниил Бернулли. [Исследование начал механики](https://nevmenandr.github.io/commentarii/articles/tomus1/bernoulli_examen_principiorum.html) (*Examen Principiorum Mechanicae*) — с. 126–140
5. Якоб Герман. [О задаче Кеплера](https://nevmenandr.github.io/commentarii/articles/tomus1/hermann_de_problemate_kepleriano.html) (*De Problemate Kepleriano*) — с. 142–149
6. Якоб Герман. [Об интегральном исчислении](https://nevmenandr.github.io/commentarii/articles/tomus1/hermann_de_calculo_integrali.html) (*De Calculo Integrali*) — с. 149–166
7. Иоганн Бернулли. [Об интегрировании дифференциальных уравнений](https://nevmenandr.github.io/commentarii/articles/tomus1/bernoulli_de_integrationibus.html) (*De Integrationibus Aequationum Differentialium*) — с. 167–184
8. Христиан Гольдбах. [О некоторых случаях интегрируемости](https://nevmenandr.github.io/commentarii/articles/tomus1/goldbach_de_casibus_integrabilibus.html) (*De Casibus quibusdam integrabilibus*) — с. 185–197
9. Николай Бернулли. [Анализ некоторых дифференциальных уравнений](https://nevmenandr.github.io/commentarii/articles/tomus1/bernoulli_analysis_aequationum.html) (*Analysis Aequationum quarundam Differentialium*) — с. 198–207
10. Христиан Гольдбах. [Метод интегрирования дифференциального уравнения](https://nevmenandr.github.io/commentarii/articles/tomus1/goldbach_methodus_integrandi.html) (*Methodus integrandi Aequationem differentialem*) — с. 207–209
11. Якоб Герман. [О сферических эпициклоидах](https://nevmenandr.github.io/commentarii/articles/tomus1/hermann_de_epicycloidibus.html) (*De Epicycloidibus Sphaericis*) — с. 210–217
12. Христиан Вольф. [Начала динамики](https://nevmenandr.github.io/commentarii/articles/tomus1/wolff_principia_dynamica.html) (*Principia Dynamica*) — с. 217–232

**Classis Secunda continens Physica:**

13. Иоганн Христиан Буксбаум. [Новые роды растений](https://nevmenandr.github.io/commentarii/articles/tomus1/buxbaum_nova_plantarum_genera.html) (*Nova Plantarum genera*) — с. 241–245
14. Георг Бернхард Бюльфингер. [О направлении тяжёлых тел в сферическом вихре](https://nevmenandr.github.io/tomus1/commentarii/articles/bulfinger_de_directione_corporum.html) (*De directione Corporum gravium in vortice Sphaerico*) — с. 245–261
15. Иоганн Георг Дю Вернуа. [Описание млечных сосудов](https://nevmenandr.github.io/commentarii/articles/tomus1/duvernoi_descriptio_vasorum.html) (*Descriptio Vasorum Chyliferorum*) — с. 262–296
16. Даниил Бернулли. [Опыт новой теории движения мышц](https://nevmenandr.github.io/commentarii/articles/tomus1/bernoulli_tentamen_novae.html) (*Tentamen novae de motu Musculorum Theoriae*) — с. 297–312
17. Даниил Бернулли. [Эксперимент относительно зрительного нерва](https://nevmenandr.github.io/commentarii/articles/tomus1/bernoulli_experimentum_circa_neruum.html) (*Experimentum circa nervum opticum*) — с. 314–317
18. Георг Бернхард Бюльфингер. [О различных более чувствительных барометрах](https://nevmenandr.github.io/commentarii/tomus1/articles/bulfinger_de_variis_barometris.html) (*De variis Barometris sensibilibus*) — с. 317–341
19. Иоганн Георг Дю Вернуа. [О грудном протоке кашалота, тюленя и слона](https://nevmenandr.github.io/commentarii/articles/tomus1/duvernoi_de_cisterna.html) (*De Cisterna et ductu Thoracico Catopardi, Phocae et Elephanti*) — с. 342–350
20. Фридрих Христофор Мейер. [О северном сиянии](https://nevmenandr.github.io/commentarii/articles/tomus1/meyer_de_luce_boreali.html) (*De Luce Boreali*) — с. 351–367
21. Пётр Антоний Микелотти. [История редкой и почти неслыханной болезни матки](https://nevmenandr.github.io/commentarii/articles/tomus1/michelotti_rari_morbi_historia.html) (*Rari ac prope inauditi ex utero morbi historia*) — с. 368–378
22. [Анатомические наблюдения](https://nevmenandr.github.io/commentarii/articles/tomus1/observationes_anatomicae.html) (*Observationes Anatomicae*) — с. 379–386

**Classis Tertia continens Historica et Critica:**

23. Теофил Сигфрид Байер. [О происхождении и древних местах обитания скифов](https://nevmenandr.github.io/commentarii/articles/tomus1/bayer_de_origine_scytharum.html) (*De origine et priscis sedibus Scytharum*) — с. 387–399
24. Теофил Сигфрид Байер. [О положении Скифии во времена Геродота](https://nevmenandr.github.io/commentarii/articles/tomus1/bayer_de_situ_scythiae.html) (*De situ Scythiae sub aetatem Herodoti*) — с. 400–424
25. Теофил Сигфрид Байер. [О Кавказской стене](https://nevmenandr.github.io/commentarii/articles/tomus1/bayer_de_muro_caucaseo.html) (*De Muro Caucaseo*) — с. 425–464

**Observationes Astronomicae Petropoli factae:**

26. Иосиф Николай Делиль и Людовик Делиль де ла Круайер. [Астрономические наблюдения](https://nevmenandr.github.io/commentarii/articles/tomus1/lisle_observationes_astronomicae.html) (*Observationes Astronomicae*) — с. 465–488

---

Последующие тома добавляются по мере обработки.

---

## Структура репозитория

```
commentarii/
├── README.md
├── LICENSE
├── CITATION.cff
│
├── xml/                              # TEI-файлы издания
│   ├── commentarii.xml               # Контейнер всего издания
│   └── tomus1/
│       ├── tomus1.xml                # Контейнер Тома I
│       ├── tomus1_titulus.xml        # Титульный лист
│       ├── tomus1_dedicatio.xml      # Посвящение
│       ├── tomus1_praefatio.xml      # Предисловие
│       ├── tomus1_index.xml          # Оглавление тома
│       ├── tomus1_classis1_titulus.xml  # Титул раздела Mathematica
│       ├── tomus1_classis2_titulus.xml  # Титул раздела Physica
│       └── ...                       # Статьи Тома I
│
├── images/                           # Изображения
│   └── tomus1/                       # Иллюстрации и рисунки Тома I
│
├── pdf/                              # Факсимиле издания
│   └── tomus1/
│       ├── tomus1_titulus.pdf        # Титульный лист
│       └── ...                       # Статьи Тома I
│
├── src/                              # Служебные скрипты
│   ├── generate_article_pages.py     # Генератор HTML-обёрток для статей
│   ├── validate_tei.py               # Валидация TEI-файлов по схеме (RelaxNG/XSD)
│   ├── check_refs.py                 # Проверка ссылок <ref target="#..."> на xml:id
│   ├── check_wellformed.py           # Быстрая проверка well-formedness XML
│   └── stats.py                      # Статистика по TEI-файлам издания
│
└── docs/                             # GitHub Pages
    ├── index.html                    # Главная страница издания
    ├── catalogue.html                # Оглавление Тома I
    ├── style.css                     # Оформление сайта и TEI-элементов
    ├── CETEI.js                      # Библиотека CETEIcean
    └── articles/                     # HTML-обёртки для статей
        ├── tomus1_titulus.html
        ├── tomus1_dedicatio.html
        ├── tomus1_praefatio.html
        ├── tomus1_index.html
        ├── hermann_de_mensura_virium.html
        ├── bulfinger_de_viribus_corpori_moto.html
        └── ...                       # По одному HTML на каждую статью
```


## Участие и обратная связь

Если вы нашли ошибку в транскрипции или хотите предложить улучшение — создайте issue в [репозитории](https://github.com/nevmenandr/commentarii) или напишите редактору.

## Лицензия

Издание распространяется на условиях лицензии **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Вы можете свободно использовать, распространять и адаптировать материалы при условии указания авторства.

## Цитирование

Если вы используете это издание в научной работе, пожалуйста, ссылайтесь на него следующим образом:

```
Орехов, Борис. Commentarii Academiae Scientiarum Imperialis Petropolitanae: Editio Digitalis. 2026. URL: https://github.com/nevmenandr/commentarii DOI: 10.5281/zenodo.23290892.
```

Машиночитаемая информация для цитирования доступна в файле [`CITATION.cff`](CITATION.cff).


## Аннотация

### Русский

Электронное научное издание «Записки Императорской Санкт-Петербургской академии наук: Цифровое издание» представляет собой цифровую публикацию томов научного журнала *Commentarii Academiae Scientiarum Imperialis Petropolitanae*, издававшегося Императорской Санкт-Петербургской академией наук с 1728 года. В издание включаются только тексты на латинском языке — статьи по математике, физике, астрономии, анатомии, естественной истории и истории. Тексты транскрибированы, исправлены от ошибок OCR и размечены в формате TEI P5.

### English

A digital edition of the *Commentarii Academiae Scientiarum Imperialis Petropolitanae*, the proceedings of the Imperial St. Petersburg Academy of Sciences, originally published in the 18th century. The edition includes only Latin texts — articles on mathematics, physics, astronomy, anatomy, natural history, and history. The texts are transcribed, corrected from OCR errors, and encoded in TEI P5.

### Latina

Editio digitalis *Commentariorum Academiae Scientiarum Imperialis Petropolitanae*, actorum Academiae Scientiarum Imperialis Petropolitanae, saeculo duodevicesimo editorum. Haec editio solos textus Latinos complectitur — commentarios de mathesi, physica, astronomia, anatomia, historia naturali atque historia. Textus transcripti, erroribus OCR purgati, et in forma TEI P5 expressi sunt.

## Контакты

[Борис Орехов / Boris Nuceus / Boris Orekhov](https://nevmenandr.github.io/): 

[![Bluesky](https://img.shields.io/badge/Bluesky-0285FF?style=for-the-badge&logo=Bluesky&logoColor=white)](https://bsky.app/profile/nevmenandr.bsky.social) [![Mastodon](https://img.shields.io/badge/-MASTODON-%232B90D9?style=for-the-badge&logo=mastodon&logoColor=white)](https://mastodon.social/@nevmenandr) [![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/schonenrede) [![X](https://img.shields.io/badge/X-%23000000.svg?style=for-the-badge&logo=X&logoColor=white)](https://x.com/nevmenandr) [![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://www.youtube.com/@schonenrede/)

[![academia Logo](https://img.shields.io/badge/academia-41454A?style=flat-square&logo=academia&logoColor=white)](https://hse-ru.academia.edu/BorisOrekhov) [![arxiv Logo](https://img.shields.io/badge/-arxiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/search/cs?searchtype=author&query=Orekhov,+B) [![dev.to Logo](https://img.shields.io/badge/dev-000000?style=flat-square&logo=dev.to&logoColor=white)](https://dev.to/nevmenandr) [![elsevier Logo](https://img.shields.io/badge/elsevier-FF6C00?style=flat-square&logo=elsevier&logoColor=white)](https://www.scopus.com/authid/detail.uri?authorId=57190401804) [![habr Logo](https://img.shields.io/badge/habr-65A3BE?style=flat-square&logo=habr&logoColor=white)](https://habr.com/ru/users/nevmenandr/) [![huggingface Logo](https://img.shields.io/badge/huggingface-FFD21E?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/nevmenandr) [![orcid Logo](https://img.shields.io/badge/orcid-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0000-0002-9099-0436) [![osf Logo](https://img.shields.io/badge/osf-2CB9F1?style=flat-square&logo=osf&logoColor=white)](https://osf.io/phy74/) 

[![pypi Logo](https://img.shields.io/badge/pypi-3775A9?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/user/nevmenandr/) [![researchgate Logo](https://img.shields.io/badge/researchgate-00CCBB?style=flat-square&logo=researchgate&logoColor=white)](https://researchgate.net/profile/Boris-Orekhov) [![semanticscholar Logo](https://img.shields.io/badge/semanticscholar-1857B6?style=flat-square&logo=semanticscholar&logoColor=white)](https://www.semanticscholar.org/author/Boris-V.-Orekhov/2080424505)  [![wikipedia Logo](https://img.shields.io/badge/wikipedia-000000?style=flat-square&logo=wikipedia&logoColor=white)](https://ru.wikipedia.org/wiki/%D0%A3%D1%87%D0%B0%D1%81%D1%82%D0%BD%D0%B8%D0%BA:Nevmenandr)


