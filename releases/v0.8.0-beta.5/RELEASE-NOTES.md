# Slidekit 0.8 beta 5

Choose the DMG for your Mac (Apple silicon or Intel), or the x64 EXE for Windows 10/11. Install the update manually. See the README for installation steps.

Both Mac builds are signed ad hoc and have no Apple notarization. The Windows installer is unsigned. Check the installer against `SHA256SUMS.txt` before opening it.

## What’s new

- Reopen your most recent available project from the start screen. In the View tab, hide all panels to make room for the slide. Toggle them back on to restore your layout.
- Replace one match or all matches in a single lesson. In a slide course, limit your search to the current scene, notes or masters. Update a shared image only where you select it.
- Compare the order of lessons, objects and triggers and see earlier images before restoring a version. Slidekit also checks for changes made by another program while you open and save a file.
- Open course reports from Problems. See which questions count toward the LMS score, review captions, collect links and export an accessibility checklist to CSV.
- Save sets of variable values to try different branches in the preview debugger. Replay recorded steps to find the first difference in slides, layers or variables.
- Set a ZIP size limit for your LMS and review the largest files before publishing. You can save an inventory with a SHA-256 checksum next to the ZIP. PDF handouts now include extra pages showing all rows of long tables.

Course files stay at v98. Keep a backup before saving projects from older versions. Courses saved in 0.8 cannot be opened in 0.7. This build uses Electron 45.8.2.

**System requirements**

Use macOS 13 or later on Apple silicon or Intel, or Windows 10/11 x64. Allow at least 1280 px of window width. The guide is available in English and Russian under Help → Guide.

**Known limitations**

- Install updates manually.
- Testing on physical machines is still pending for credential storage, Windows registry policies and command-line assistants installed with npm, nvm-windows, Volta or Scoop. Slidekit may miss launchers installed by Volta.
- On Windows, simulation recording, MP4 export, personal data checks and system voices still need testing on physical machines.
- The in-app preview shows the first frame of a Rive animation. Use Open in Browser to see it play. Files created on Rive’s free plan include a splash screen.
- Voice services other than system voices require your own key or your organization’s model.

Send feedback to nvadeveloper@gmail.com or use Help → Report a Problem or Suggest an Idea… in the app.

---

# Slidekit 0.8 бета 5

Для Mac выберите DMG под Apple silicon или Intel. Для Windows 10/11 x64 скачайте EXE. Обновление устанавливается вручную. Инструкция есть в README.

Обе сборки Mac подписаны локально (ad hoc), без нотаризации Apple. Установщик Windows без подписи. Перед запуском сверьте SHA-256 скачанного файла с `SHA256SUMS.txt`.

## Что нового

- Вернитесь к последнему доступному проекту прямо со стартового экрана. В меню «Вид» включите «Только холст», чтобы убрать все панели. Повторное нажатие вернёт вашу раскладку.
- В лонгриде замените одно совпадение или все в выбранном уроке. На слайдах ограничьте поиск текущей сценой, заметками или мастерами. Общую картинку теперь можно обновить только в выбранных местах.
- Перед восстановлением версии сравните порядок уроков, объектов и триггеров, посмотрите прежние иллюстрации. При открытии и сохранении редактор проверяет, менялся ли файл в другой программе.
- В «Проблемах» откройте «Отчёты по курсу». Проверьте, какие вопросы влияют на балл в LMS, вычитайте субтитры, соберите ссылки и выгрузите список проверок доступности в CSV.
- В отладке просмотра сохраните наборы значений переменных для разных веток. Повторите записанные шаги, чтобы найти первое расхождение в слайдах, слоях или переменных.
- Перед публикацией задайте лимит размера ZIP для LMS и проверьте самые тяжёлые файлы. При экспорте можно сохранить рядом с архивом опись с SHA-256. В раздаточном PDF длинные таблицы печатаются целиком на дополнительных страницах.

Формат курса остался v98. Сохраните копию старого проекта перед обновлением. Курсы, сохранённые в 0.8, не открываются в 0.7. В сборке используется Electron 45.8.2.

**Системные требования**

Подойдёт macOS 13 или новее на Apple silicon или Intel либо Windows 10/11 x64. Ширина окна — от 1280 пикселей. Руководство на русском и английском доступно в меню «Справка → Руководство».

**Известные ограничения**

- Обновления устанавливаются вручную.
- На реальных компьютерах предстоит проверить хранение ключей, политики из реестра Windows и подключение ассистентов, установленных через npm, nvm-windows, Volta или Scoop. Редактор может не найти программы, установленные через Volta.
- В Windows ещё нужно проверить запись симуляций, экспорт MP4, поиск персональных данных и системные голоса.
- В редакторе виден первый кадр анимации Rive. Чтобы посмотреть анимацию, нажмите «Открыть в браузере». Файлы из бесплатного плана Rive содержат заставку.
- Для озвучки через внешние службы нужен свой ключ или модель вашей организации.

Напишите на nvadeveloper@gmail.com или выберите в программе «Справка → Сообщить о проблеме или предложить идею…».
