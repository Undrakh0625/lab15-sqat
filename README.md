# Лаб 15 — Git workflow, PR review, CI

Овог нэр: Эрдэнэцогт Ундрах
Оюутны код: B252270135
GitHub: Undrakh0625

## Орчин (results/versions.txt)

```text
java version "25.0.2" 2026-01-20 LTS
Java(TM) SE Runtime Environment (build 25.0.2+10-LTS-69)
Java HotSpot(TM) 64-Bit Server VM (build 25.0.2+10-LTS-69, mixed mode, sharing)
Apache Maven 3.10.0 (c43a36b8d67be7e0805a411bc0898af1a51f5472)
Maven home: /opt/homebrew/Cellar/maven/3.10.0/libexec
Java version: 27.0.1.0.3, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk/27.0.1.0.3/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8, time zone: Asia/Ulaanbaatar
OS name: "mac os x", version: "26.7.3", arch: "aarch64", family: "mac"
```

## Хэсэг 1: Хамгаалагдсан main

Ruleset (Active, target: main, bypass хоосон): Restrict deletions, Block force pushes, Require a pull request before merging, Require status checks to pass (`build`, branch up to date).

Эхний оролдлогод ruleset хадгалагдаагүй байсан тул main руу шууд push хийсэн 4 туршилтын commit орсон. Force push хийлгүй revert-ээр буцааж, ruleset-ийг зөв үүсгэсний дараа татгалзсан (results/direct-push-rejected.txt):

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.        
remote: - Changes must be made through a pull request.        
remote: - Required status check "build" is expected.        
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 2-3: PR #1 — multiply, divide

PR #1: https://github.com/Undrakh0625/lab15-sqat/pull/1

Хамтрагчтай цаг тохироогүй тул ганцаарчилсан хувилбараар хийсэн: PR нээснээс 1 цагийн дараа өөрийн PR-аа checklist-ээр шалгаж 3 inline сэтгэгдэл бичиж, Gemini-ээр review хийлгэсэн (review-ai.md).

| Олдвор | Checklist | Хариу |
|---|---|---|
| `multiply(Integer.MAX_VALUE, 2)` overflow | 1. Зөв байдал | Зассан: `Math.multiplyExact` + тест |
| `divide(Integer.MIN_VALUE, -1)` overflow | 1. Зөв байдал | Зассан: `ArithmeticException` + тест |
| `assertThrows` мессежийг шалгахгүй | 2. Тестүүд | Зассан: `getMessage()` шалгадаг болсон |
| AI: `divide(0, 5)`, сөрөг хуваагч тестгүй | 2. Тестүүд | Зассан: тест нэмсэн |
| AI: Javadoc-д `@param`, `@return` байхгүй | 3. Уншигдах байдал | Няцаасан: starter-ийн нэг мөр Javadoc хэв маяг, Checkstyle шаарддаггүй |

AI-ийн 5 олдвороос 1 нь худал дохио (20%), Лекц 15-ын ~25%-тай ойролцоо.

## Хэсэг 4: PR #2 — улаан CI

PR #2: https://github.com/Undrakh0625/lab15-sqat/pull/2

1-р commit — Checkstyle улаан (results/pr2-1-checkstyle.txt):

```text
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[26,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[27,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[28,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[28,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[28,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[28,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

2-р commit — JaCoCo улаан (results/pr2-2-coverage.txt):

```text
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.50, but expected minimum is 0.80
```

3-р commit — ногоон (results/pr2-3-green.txt):

```text
[INFO] You have 0 Checkstyle violations.
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

Эхний логт JaCoCo гараагүй нь Maven-ий lifecycle-ээс болсон: Checkstyle `validate` үе шатанд эхэлж ажиллаж, зөрчил олмогц build зогсдог тул `verify` үе шатны JaCoCo хүртэл хүрээгүй.

Тэмдэглэл: алдаанаас болж percentOf-ийн 2 commit PR #1-ийн branch руу орсон тул force push хийлгүй revert-ээр буцаасан, үүнээс болж PR #2 нь PR #1-ээс өмнө merge хийгдсэн.

## Дүгнэлт

Review-гээр CI барьж чадахгүй зүйл олдсон: multiply, divide-ийн int overflow нь бүх хаалгыг давж ногоон гарч байсан, учир нь ийм тест бичигдээгүй байсан. CI харин хүний анзаарахгүй хэв маягийн зөрчил (зайгүй оператор, {}-гүй if, буруу нэр) болон тестгүй мөрүүдийг тогтвортой барьсан. PR #2-т CI улаан байх үед merge түгжигдсэн нь хаалга хүнээс хамаарахгүй ажилладгийг харуулсан. Жижиг PR хурдан шалгагдаж, засвар нэг commit-оор шийдэгдсэн тул «жижиг PR, түргэн эргэлт» зарчим батлагдсан. Ruleset хадгалагдаагүйгээс main руу commit орсон нь хамгаалалтыг заавал туршиж байж итгэх ёстойг сургасан. AI review нэг шинэ олдвор нэмсэн ч нэг худал дохио өгсөн тул шийдвэрийг хүн гаргах шаардлагатай. Энэ процессыг багийн төсөлдөө хэрэглэнэ.
