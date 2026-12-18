# Лаб 15 — Git workflow, PR review, CI

**О. Доржсамбуу · B232270071**

```text
openjdk version "25.0.2" 2026-01-20 LTS
OpenJDK Runtime Environment Temurin-25.0.2+10 (build 25.0.2+10-LTS)
OpenJDK 64-Bit Server VM Temurin-25.0.2+10 (build 25.0.2+10-LTS, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\Program Files\Apache\Maven\apache-maven-3.9.16
Java version: 25.0.2, vendor: Eclipse Adoptium, runtime: C:\Users\User\AppData\Local\Programs\Eclipse Adoptium\jdk-25.0.2.10-hotspot
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

## Main хамгаалалт

Идэвхтэй ruleset нь PR, ногоон build, шинэ суурь branch шаарддаг бөгөөд force push хориглосон. Ганцаарчилсан review-ийн approval 0, bypass жагсаалт хоосон. Шууд push хийхэд GitHub GH013 болон Changes must be made through a pull request гэж буцаасан. [Дүрмийн гаралт](results/main-rules.txt) · [Татгалзсан push](results/direct-push-rejected.txt)

Starter-ийн локал болон GitHub build-д Checkstyle 0 зөрчил, 4 тест бүгд амжилттай, JaCoCo хамралтын шалгалт тэнцсэн. [Starter локал гаралт](results/mvn-verify-start.txt) · [Starter CI](https://github.com/HItaniltsiy/Lab15_Git_workflow/actions/runs/49888700492) · [Орчны хувилбарууд](results/versions.txt)

## PR #1 — Үржүүлэх, хуваах

Үржүүлэхэд эерэг, тэг, сөрөг утгыг шалгасан. Хуваахад яг хуваагдах, сөрөг үр дүнг тэг рүү таслах, тэг хуваарьт IllegalArgumentException шидэхийг шалгасан. Анхны локал болон CI build-д 10 тест тэнцсэн. Review-ийн засвар хийсний дараа 11 тест тэнцэв. [PR #1](https://github.com/HItaniltsiy/Lab15_Git_workflow/pull/1) · [Анхны CI](https://github.com/HItaniltsiy/Lab15_Git_workflow/actions/runs/49896749390) · [Review-ийн дараах CI](https://github.com/HItaniltsiy/Lab15_Git_workflow/actions/runs/50251349404) · [Локал гаралт](results/mvn-verify-pr1-review.txt)

| Review-ийн олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| [Хуваалтын Javadoc-д таслалт ба exception-ийн гэрээг тодруулах](https://github.com/HItaniltsiy/Lab15_Git_workflow/pull/1#discussion_r4974418452) | Уншигдах байдал | Зөвшөөрсөн. Тэг рүү таслах дүрэм, тэг хуваарийн exception-ийг Javadoc-д бичсэн. |
| [Сөрөг хуваарьтай бутархай үр дүнг тусад нь шалгах](https://github.com/HItaniltsiy/Lab15_Git_workflow/pull/1#discussion_r4974419394) | Тестүүд | Зөвшөөрсөн. `assertEquals(-3, calc.divide(7, -2))` нэмсэн. |

[AI review-ийн дэлгэрэнгүй](review-ai.md)

## PR #2 — Percent ба CI-ийн хаалгууд

- Зориудын эхний хувилбар Checkstyle дээр You have 6 Checkstyle violations гэж унасан. Checkstyle Maven-ийн validate шатанд унасан тул verify шатны JaCoCo ажиллаагүй. [Локал гаралт](results/pr2-1-checkstyle.txt) · [CI](https://github.com/HItaniltsiy/Lab15_Git_workflow/actions/runs/50028706237)
- Хэв маягийг засахад 10 тест тэнцэж, JaCoCo дээр lines covered ratio is 0.70, but expected minimum is 0.80 гэж унасан. [Локал гаралт](results/pr2-2-coverage.txt) · [CI](https://github.com/HItaniltsiy/Lab15_Git_workflow/actions/runs/50107702183)
- Бутархай хувь болон тэг хуваарьт хоёр тест нэмэхэд локал build дээр 12 тест тэнцэж, хамралтын босго давсан. [Локал гаралт](results/pr2-3-green.txt) · [PR #2](https://github.com/HItaniltsiy/Lab15_Git_workflow/pull/2) · [Ногоон CI](https://github.com/HItaniltsiy/Lab15_Git_workflow/actions/runs/50109997287)

[PR #2-ын self-review](https://github.com/HItaniltsiy/Lab15_Git_workflow/pull/2#pullrequestreview-6406708729)-ээр `return 0.0` гэж буцаах төрлийг тодруулах, Javadoc-д тэг хуваарийг тайлбарлах, тэг хүртвэр болон тэнцүү хоёр утгын тест нэмэх санал гарсан. Эдгээр гурван саналыг хэрэгжүүлж, PR #1-ийн нэмэлт тесттэй нийлээд нийт 15 тест локал build-д тэнцсэн. GitHub Actions мөн ногоон болсон. [Review-ийн дараах гаралт](results/pr2-4-review.txt) · [CI](https://github.com/HItaniltsiy/Lab15_Git_workflow/actions/runs/50255880626)

## Дүгнэлт

Review-ээр бүхэл хуваалтын таслалт болон exception-ийн гэрээг интерфэйсээс ойлгох боломжийг шалгасан. Тестийн review нь сөрөг хуваарийн тусдаа тохиолдлыг санал болгосон. Checkstyle нэршил, хаалт, операторын зайны зөрчлийг автоматаар барьсан. JaCoCo бүх тест ногоон байхад хувийн тооцооны шинэ мөрүүдийг тест ажиллуулаагүйг илрүүлсэн. Percent өөрчлөлтийг гурван жижиг commit болгосноор build бүрд аль шалгалт унасныг тодорхой харах боломжтой болсон. Дараагийн төсөлд PR-ийг нэг өөрчлөлтөөр хязгаарлаж, ногоон build-ийн хамт review-ийн олдворт хариулсан түүхийг хадгална.
