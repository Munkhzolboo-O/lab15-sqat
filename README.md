# Лабораторийн ажил №15
## Git workflow, PR review ба CI

- Хичээл: F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест
- Оюутан: Оюунсүрэн Мөнхзолбоо
- Оюутны код: B210910878
- GitHub: Munkhzolboo-O
- Гүйцэтгэсэн огноо: 2026.12.20
- Гүйцэтгэлийн хэлбэр: Ганцаарчилсан

## 1. Ажлын зорилго

Git workflow, Pull Request, code review болон CI шалгалтыг
Maven төсөл дээр хэрэгжүүлэх. Main салбарыг хамгаалж,
алдаатай код нэгтгэгдэхээс хэрхэн сэргийлж байгааг турших.

## 2. Ажлын орчин

```text
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
[1mApache Maven 3.8.7[m
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.18.58.1-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

### Анхны шалгалт

Анхны Maven build дээр compiler plugin-ийн хувилбартай
холбоотой алдаа гарсан. Java 17-той нийцүүлэхийн тулд
maven-compiler-plugin 3.13.0 хувилбарыг тохируулсан.
CI шалгалтын шаардлагуудыг өөрчлөөгүй.

| Шалгалт | Үр дүн |
|---|---|
| Checkstyle | 0 зөрчил |
| JUnit | 4 тест амжилттай |
| JaCoCo | Шаардлага хангасан |
| Maven | BUILD SUCCESS |

Нотолгоо:
- [Compiler алдаа](results/mvn-verify-compiler-fail.txt)
- [Анхны амжилттай build](results/mvn-verify-start.txt)

## 3. Хэсэг 1 — Main салбарын хамгаалалт

GitHub дээр public репозитор үүсгэж, Protect main
нэртэй ruleset тохируулсан.

| Тохиргоо | Утга |
|---|---|
| Target branch | main |
| Enforcement | Active |
| Require pull request | Enabled |
| Required approvals | 0 |
| Required status check | build |
| Require branches to be up to date | Enabled |
| Block force pushes | Enabled |
| Restrict deletions | Enabled |
| Bypass list | Empty |

Ганцаарчилсан хувилбараар ажилласан тул Required approvals
утгыг 0 болгосон.

### Main руу шууд push хийх туршилт

Main салбар руу шууд commit push хийхэд GitHub дараах
алдааг өгч өөрчлөлтийг хүлээн аваагүй.

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
```

Ингэснээр өөрчлөлтийг зөвхөн Pull Request болон CI
шалгалтаар дамжуулан main салбарт нэгтгэх боломжтой болсон.

Нотолгоо: [direct-push-rejected.txt](results/direct-push-rejected.txt)

## 4. Хэсэг 2 — PR #1: Multiply болон Divide

PR: https://github.com/Munkhzolboo-O/lab15-sqat/pull/1

Branch: feature/multiply-divide

Calculator класст дараах функцүүдийг нэмсэн.

- multiply(a, b): Хоёр бүхэл тоог үржүүлэх.
- divide(a, b): Хоёр бүхэл тоог хуваах.
- Тэгээр хуваах үед IllegalArgumentException үүсгэх.

Үржүүлэх үйлдлийн эерэг, сөрөг болон тэг утгыг
шалгасан. Хуваах үйлдлийн энгийн тохиолдол,
бүхэл тоон таслалт болон тэгээр хуваах алдааг
JUnit тестээр шалгасан.

Анхны PR дээр нийт 10 тест амжилттай болсон.

Нотолгоо: [mvn-verify-pr1.txt](results/mvn-verify-pr1.txt)

## 5. Хэсэг 3 — Code review

PR нээснээс хойш нэг цаг гаруй завсарлаж,
review-checklist.md файлын дагуу өөрийн кодыг шалгасан.
Мөн ChatGPT ашиглан AI review хийж, олдвор бүрийг
үнэлэн шийдвэрээ PR-ийн сэтгэгдэлд бичсэн.

### Review-ийн олдворууд

| Олдвор | Checklist-ийн чиглэл | Авторын шийдвэр |
|---|---|---|
| Бүхэл тоон хуваалтын таслалт тодорхойгүй | Readability | Зөвшөөрсөн. Javadoc тайлбарыг сайжруулсан. |
| Сөрөг хуваагчийн тест байхгүй | Tests | Зөвшөөрсөн. divideNegativeDivisor тест нэмсэн. |
| AI-01: Үржүүлэх үед int overflow үүсэх боломжтой | Correctness | Татгалзсан. Overflow зохицуулалт лабораторийн шаардлагад байхгүй. |
| AI-02: Integer.MIN_VALUE / -1 үед overflow үүсэх боломжтой | Correctness | Татгалзсан. Java-ийн стандарт int үйлдлийг хэвээр үлдээсэн. |
| AI-03: Exception-ийн мессежийг шалгаагүй | Tests | Зөвшөөрсөн. assertEquals ашиглан мессежийг шалгасан. |
| AI-04: @Test annotation-ийн догол мөр зөрүүтэй | Readability | Зөвшөөрсөн. Догол мөрийг зассан. |

AI review-ийн 4 олдвороос 2-ыг зөвшөөрч,
2-ыг үндэслэлтэйгээр татгалзсан.

### Review-ийн дараах үр дүн

- Нийт тест: 11
- Failures: 0
- Errors: 0
- Skipped: 0
- Coverage: Шаардлага хангасан
- BUILD SUCCESS
- GitHub CI: PASS
- PR #1: Squash and merge

Нотолгоо:
- [Review checklist](review-checklist.md)
- [AI review](review-ai.md)
- [Self-review build](results/mvn-verify-review.txt)
- [AI review build](results/mvn-verify-ai-review.txt)

## 6. Хэсэг 4 — PR #2: CI шалгалтыг зориуд унагаах

PR: https://github.com/Munkhzolboo-O/lab15-sqat/pull/2

Branch: feature/percent

### Commit 1 — Checkstyle FAIL

Commit: 7d44769

Percent_Of функцийг зориудаар буруу нэршил,
хаалтгүй if нөхцөл болон зайгүй оператор ашиглан бичсэн.

```text
MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
NeedBraces: 'if' construct must use '{}'s.
WhitespaceAround: '*' is not followed by whitespace.
WhitespaceAround: '*' is not preceded with whitespace.
WhitespaceAround: '/' is not followed by whitespace.
WhitespaceAround: '/' is not preceded with whitespace.
```

Нийт 6 Checkstyle зөрчил илэрсэн.

```text
You have 6 Checkstyle violations.
BUILD FAILURE
```

GitHub CI 11 секундийн дараа FAIL болсон бөгөөд
merge хийх товч идэвхгүй болсон.

Нотолгоо: [pr2-1-checkstyle.txt](results/pr2-1-checkstyle.txt)

### Commit 2 — JaCoCo FAIL

Commit: 72229c1

Функцийн нэрийг percentOf болгон өөрчилж,
if нөхцөлд хаалт нэмэн операторын зайг зассан.
Гэхдээ энэ шатанд зориудаар тест нэмээгүй.

Checkstyle амжилттай болж, өмнөх 11 тест бүгд
тэнцсэн боловч JaCoCo дараах алдааг өгсөн.

```text
Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
BUILD FAILURE
```

Бодит хамралт 70%, шаардлагатай доод хамралт 80%
байсан тул build амжилтгүй болсон.

GitHub CI 15 секундийн дараа FAIL болсон бөгөөд
merge хийх боломжгүй хэвээр байсан.

Нотолгоо: [pr2-2-coverage.txt](results/pr2-2-coverage.txt)

### Commit 3 — Бүх шалгалт PASS

percentOf функцэд дараах 3 тестийг нэмсэн.

| Тест | Оролт | Хүлээгдэж буй үр дүн |
|---|---|---|
| percentBasic | 1, 4 | 25.0 |
| percentFraction | 1, 3 | 33.333 орчим |
| percentZeroDivisor | 10, 0 | 0.0 |

```text
Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
All coverage checks have been met.
BUILD SUCCESS
```

GitHub CI 13 секундэд амжилттай дууссан.
PR #2-ыг ногоон CI-тайгаар main салбарт нэгтгэсэн.

Нотолгоо: [pr2-3-green.txt](results/pr2-3-green.txt)

### CI шалгалтын нэгдсэн үр дүн

| Шалгалт | Commit 1 | Commit 2 | Commit 3 |
|---|---|---|---|
| Checkstyle | FAIL (6) | PASS | PASS |
| JUnit | Ажиллаагүй | 11/11 | 14/14 |
| JaCoCo | Ажиллаагүй | FAIL (70%) | PASS |
| Maven build | FAIL | FAIL | PASS |
| GitHub CI | Улаан | Улаан | Ногоон |

### Maven lifecycle-ийн тайлбар

Maven build нь үе шат дараалан ажилладаг.
Checkstyle нь validate үе шатанд кодын бичиглэлийг шалгана.
JUnit тестүүд test үе шатанд ажиллана.
JaCoCo coverage шалгалт verify үе шатанд хийгдэнэ.

Эхний commit дээр Checkstyle validate үе шатанд
алдаа өгсөн учраас Maven дараагийн үе шат руу
шилжээгүй. Иймээс эхний логт JaCoCo-ийн үр дүн
гараагүй. Checkstyle-ийн алдааг зассаны дараа
JaCoCo ажиллаж, тестийн хамралт хангалтгүй
байгааг илрүүлсэн.

## 7. Төслийг ажиллуулах

Java 17 болон Maven шаардлагатай.

```bash
git clone https://github.com/Munkhzolboo-O/lab15-sqat.git
cd lab15-sqat
mvn -B clean verify
```

Хүлээгдэж буй үр дүн:

- Checkstyle: 0 зөрчил
- JUnit: 14 тест амжилттай
- JaCoCo: 80%-ийн доод шаардлага хангасан
- BUILD SUCCESS

## 8. Дүгнэлт

Энэхүү лабораторийн ажлаар Git workflow, Pull Request,
code review болон CI шалгалтыг бодитоор хэрэгжүүлж сурсан.
Code review хийх үед CI илрүүлээгүй тайлбарын дутагдал
болон нэмэлт тест шаардлагатай тохиолдлуудыг олсон.
AI review нь overflow болон exception мессежтэй холбоотой
асуудлыг анхаарахад тусалсан.
CI нь кодын бичиглэлийн зургаан зөрчил болон тестийн
хамралт 70% байгааг автоматаар илрүүлсэн.
Main салбарын хамгаалалт нь шалгалтад тэнцээгүй кодыг
нэгтгэхээс сэргийлж байгааг туршилтаар баталсан.
Жижиг өөрчлөлтүүдийг тусдаа commit болон PR-аар хийх нь
алдааны шалтгааныг хурдан олоход илүү хялбар байсан.
Цаашид курсын төслүүддээ branch protection, code review
болон автомат CI шалгалтыг ашиглана.
