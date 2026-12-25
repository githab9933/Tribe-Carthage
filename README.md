# Карфаген • Carthage
![Ганнібал і пунічна гавань](Qart.png)

Фанатське плем’я для The Battle of Polytopia 2.18.3.16970 і [PolyMod 2.0.0](https://github.com/PolyModdingTeam/PolyMod). Українські й англійські підписи. Для української потрібен окремий мовний пакет.

## Windows
Завантажте [Carthage.polymod](Carthage.polymod), покладіть у Mods поряд із Polytopia.exe і запустіть через PolyMod Launcher. Виберіть Карфаген серед особливих племен. Використовуйте лише одну версію. Для незавершеної партії залиште той самий набір і версії модів, з якими починали.

* Ганнібал починає з розвідкою. Після підвищення до ветерана його бійці на восьми сусідніх клітинках завдають на 1 більше шкоди під час атаки. Сам полководець бонусу не отримує.
* Нумідійці обходять зону контролю. Якщо руїни дають військо, до вас приєднуються кельти.
* Слон має 45 здоров’я. З місця б’є з силою 5 і може кинути дротик на дві клітинки. Баржа беззбройна.
* Бірема розвідує берег, квінкверема відходить після тарана, облогова галера веде вогонь на три клітинки. Жрець Таніт прискорює сусідні дружні кораблі на один крок.
* Пам’ятки використовують стандартні завдання гри. Святилище Таніт, ступінчаста вежа, кругла гавань, скарбниця, монумент слону, Бірса й маяк відповідають слотам 1–7. Пальмовий гай зберігає звичайні правила ферми.

## Android preview
[Carthage-Android-preview.polymod](Carthage-Android-preview.polymod) — експериментальний пакет даних для сумісного завантажувача. Офіційна підтримка Android ще в розробці. На телефоні не перевірено. Це не APK. Без C# немає аури, морського прискорення та подвійної атаки. Слон стріляє, кельти замінюють мечників.

## Build
Install .NET 8 SDK and Python 3.12. Launch the modded Windows game once to generate interop assemblies. Set the Game property in code/Carthage.csproj if Steam is installed elsewhere.

```sh
python -m pip install resvg-py Pillow
dotnet build code
python build.py
python mobile.py
python verify.py
```

## Історичні орієнтири
[Полібій про похід Ганнібала](https://penelope.uchicago.edu/Thayer/e/roman/texts/polybius/3%2A.html), [стела Таніт](https://artsandculture.google.com/asset/limestone-stela-with-images-of-the-goddess-tanit/6wEA3B3SGovLCw?hl=en), [іберійські рудники](https://ancientmines.ispc.cnr.it/the-iberian-peninsula/). Прапори, споруди й здібності є ігровими інтерпретаціями.
