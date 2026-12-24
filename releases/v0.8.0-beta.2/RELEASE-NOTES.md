# Slidekit 0.8 beta 2

Choose the DMG for your Mac (Apple silicon or Intel), or the x64 EXE for Windows 10/11. Install the update manually. See the README for installation steps.

Both Mac builds are signed ad hoc and have no Apple notarization. The Windows installer is unsigned. Check the installer against `SHA256SUMS.txt` before opening it.

- Use `/copy` to replace a photo on a duplicate slide or `/chapter` to build a chapter from existing slides. Review the chapter before applying it. Internal links point to the new slides. One undo removes the whole chapter. Copied questions still belong to the original quiz.
- Try `/menu` to reuse a group of buttons and `/variable` to add a counter to a button.
- Attach a review file to the assistant to prepare changes for your approval. Ask it to check the course and open export settings for SCORM, web or a reviewer copy.
- Jump from an export error to the setting that needs attention. Text and table controls stay on screen at larger interface sizes.
- Undo table edits and timeline moves. Working on a nearby drag-and-drop exercise preserves earlier answers.
- Compare extracted lines with the proposed edits. Add a missed request to your draft with the file name and line number.
- Review each occurrence of an image separately, including repeated images in galleries.
- Each ZIP includes only the player needed for its format.
- Pick a cover photo when creating a longread. The preview stays in place as you scroll through the settings.
- Copy the ZIP path or return to export settings for another format. Each manual export lets you choose a destination.
- Switching courses cancels pending saves to a closed workspace. Delayed errors stay with the course they belong to.
- Switching languages keeps typed answers and author text that matches menu commands. A label that exactly matches a standard course phrase can still be translated.
- SCORM uses less space for untouched objects. Existing v1 bookmarks remain readable. Test a resumed attempt in your LMS before replacing a live course.
- Windows can find npm installations of Codex and Claude in more locations. Please report results on your Windows setup.
- Question prompts follow their layouts, and the player can switch to a prepared slide without a loading flash.

Course files stay at v98. Keep a backup before saving projects from older versions. Courses saved in 0.8 cannot be opened in 0.7. This build uses Electron 45.8.2.

**Requirements:** macOS 13 or later (Apple silicon or Intel), Windows 10/11 x64, a window at least 1280 px wide. **Guide:** Help → Guide in the app, in English and Russian.

**Known limitations**

- No automatic updates yet: install new versions by hand.
- Not yet tried on real machines — tell us how it goes: keys kept by the newer key-store methods in the macOS Keychain and in Windows; Claude Code and Codex installed with npm, nvm-windows, Volta or scoop; the policy from the Windows registry. Volta's own launchers may not be found yet.
- On Windows, recording simulations, the MP4 video, finding personal data and the system's voices have not been tried on real machines yet.
- A Rive animation shows its first frame in the editor's preview — check it with «Open in browser». Files from Rive's free plan show Rive's splash screen.
- Voice services other than the system's need your own key or your company's model.

**Feedback:** nvadeveloper@gmail.com or Help → Report a Problem or Suggest an Idea… in the app.

---

# Slidekit 0.8 бета 2

Для Mac выберите DMG под Apple silicon или Intel. Для Windows 10/11 x64 скачайте EXE. Обновление устанавливается вручную. Инструкция есть в README.

Обе сборки Mac подписаны локально (ad hoc), без нотаризации Apple. Установщик Windows без подписи. Перед запуском сверьте SHA-256 скачанного файла с `SHA256SUMS.txt`.

- Через `/копия` замените фото на копии слайда. Через `/глава` соберите новую главу по образцу и проверьте её перед вставкой. Внутренние переходы ведут к новым слайдам. Одна отмена убирает всю главу. Копии вопросов остаются в исходном тесте.
- Используйте `/меню` для переноса группы кнопок и `/переменная` для создания счётчика нажатий.
- Прикрепите файл с замечаниями в ассистенте и проверьте предложенные правки перед применением. В чате можно запустить проверку курса и выбрать формат экспорта.
- Из сообщения об ошибке экспорта можно перейти к нужной настройке. При увеличении интерфейса панели текста и ячеек остаются на экране.
- Исправлена отмена правок таблицы и перемещений на таймлайне. Перетаскивание в соседнем упражнении сохраняет предыдущие ответы.
- Сверяйте строки файла с предложенными правками. Пропущенное замечание можно добавить в черновик с именем файла и номером строки.
- Проверяйте каждое вхождение картинки отдельно, даже если одна иллюстрация в галерее повторяется.
- В ZIP попадает только нужная для выбранного формата версия плеера.
- При создании лонгрида можно сразу добавить фото обложки. Образец остаётся на месте при прокрутке настроек.
- В окне готового ZIP можно скопировать путь и вернуться к настройкам для выгрузки в другом формате. При ручном экспорте вы каждый раз выбираете место сохранения.
- При смене курса отменяется отложенная синхронизация прежней рабочей копии. Запоздалые ошибки не всплывают в новом курсе.
- Смена языка сохраняет ответы для ввода и авторские фразы, совпавшие с командами меню. Надпись, полностью совпавшая со стандартной фразой курса, всё ещё может перевестись.
- Нетронутые объекты занимают меньше места в закладках SCORM. Прежние закладки v1 читаются. Перед заменой курса проверьте возобновление попытки в своей LMS.
- В Windows расширен поиск Codex и Claude, установленных через npm. Будем рады обратной связи о работе на вашем компьютере.
- Заголовки вопросов учитывают макет. При переходе к подготовленному слайду плеер пропускает лишний кадр загрузки.

Формат курса остался v98. Сохраните копию старого проекта перед обновлением. Курсы, сохранённые в 0.8, не открываются в 0.7. В сборке используется Electron 45.8.2.

**Требования:** macOS 13 и новее (Apple silicon или Intel), Windows 10/11 x64, окно не уже 1280 px. **Руководство:** «Справка → Руководство» в программе, на русском и английском.

**Известные ограничения**

- Автообновления пока нет: новые версии ставятся вручную.
- Ещё не проверено на настоящих машинах — расскажите, как пройдёт: ключи в Связке ключей macOS и в Windows с новыми методами хранилища; Claude Code и Codex, поставленные через npm, nvm-windows, Volta или scoop; политика из реестра Windows. Собственные запускатели Volta пока могут не находиться.
- На Windows запись симуляций, ролик MP4, поиск личных данных и голоса системы ещё не проверены на настоящих машинах.
- В просмотре внутри редактора анимация Rive показывает первый кадр — проверяйте её через «Открыть в браузере». Файлы с бесплатного тарифа Rive показывают заставку Rive.
- Голосовым службам, кроме системной, нужен свой ключ или модель компании.

**Обратная связь:** nvadeveloper@gmail.com или «Справка → Сообщить о проблеме или предложить идею…» в программе.
