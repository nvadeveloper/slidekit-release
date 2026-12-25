# Slidekit 0.8 beta 3

Choose the DMG for your Mac (Apple silicon or Intel), or the x64 EXE for Windows 10/11. Install the update manually. See the README for installation steps.

Both Mac builds are signed ad hoc and have no Apple notarization. The Windows installer is unsigned. Check the installer against `SHA256SUMS.txt` before opening it.

## What’s new

- Turn an existing chapter into a new one with `/buildchapter`. Leave the material blank for a local copy or add a brief for AI adaptation. Internal links follow the copies. You can give the new chapter its own quiz score. Review the changes and undo the whole chapter in one step.
- Type `@` to distinguish a reference from an edit target. A queued request remembers your selection. If a reply would overwrite a manual edit, you can compare the two versions first.
- Pin a source document for subsequent messages in this chat. Save reusable prompts with fields such as `[Topic]` in `/templates`.
- Use `/replace` to update text or inline button icons on several slides. Exclude individual matches before applying the changes.
- Run `/run` to test direct links, correct and incorrect single-choice answers, and quiz retries. Open a slide from the results. Check conditional paths manually in preview.
- Drag the timeline ruler to scroll. Changing the slide background and editing a list in a longread keep your place. Learners can scroll to the last row of a tall table.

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

# Slidekit 0.8 бета 3

Для Mac выберите DMG под Apple silicon или Intel. Для Windows 10/11 x64 скачайте EXE. Обновление устанавливается вручную. Инструкция есть в README.

Обе сборки Mac подписаны локально (ad hoc), без нотаризации Apple. Установщик Windows без подписи. Перед запуском сверьте SHA-256 скачанного файла с `SHA256SUMS.txt`.

## Что нового

- Соберите следующую главу по образцу первой через `/сборка`. Оставьте поле материала пустым для локальной копии или добавьте задание для адаптации с ИИ. Переходы между слайдами сохранятся в копии. Можно назначить отдельную оценку за тест. Проверьте изменения перед вставкой. Одна отмена уберёт всю главу.
- Через `@` укажите, что взять за образец и что изменить. Задание в очереди запомнит выделение. Если ответ затронет вашу ручную правку, редактор предложит сравнить версии.
- Закрепите документ для следующих сообщений в этом чате. Через `/мои` сохраните поручения с полями, например `[Тема]` и `[Аудитория]`.
- Через `/замена` меняйте текст и встроенные значки кнопок на нескольких слайдах сразу. Перед применением можно исключить отдельные совпадения.
- Команда `/прогон` проверяет прямые переходы, верные и неверные ответы в вопросах с одним вариантом и повтор теста. Из результатов можно открыть слайд. Ветки с условиями пройдите вручную в предпросмотре.
- Таймлайн можно прокручивать за линейку. Выбор фона слайда и правка списка в лонгриде больше не сдвигают содержимое. Высокую таблицу на слайде ученик может прокрутить до последней строки.

Формат курса остался v98. Сохраните копию старого проекта перед обновлением. Курсы, сохранённые в 0.8, не открываются в 0.7. В сборке используется Electron 45.8.2.

**Требования:** macOS 13 и новее (Apple silicon или Intel), Windows 10/11 x64, окно не уже 1280 px. **Руководство:** «Справка → Руководство» в программе, на русском и английском.

**Известные ограничения**

- Автообновления пока нет: новые версии ставятся вручную.
- Ещё не проверено на настоящих машинах — расскажите, как пройдёт: ключи в Связке ключей macOS и в Windows с новыми методами хранилища; Claude Code и Codex, поставленные через npm, nvm-windows, Volta или scoop; политика из реестра Windows. Собственные запускатели Volta пока могут не находиться.
- На Windows запись симуляций, ролик MP4, поиск личных данных и голоса системы ещё не проверены на настоящих машинах.
- В просмотре внутри редактора анимация Rive показывает первый кадр — проверяйте её через «Открыть в браузере». Файлы с бесплатного тарифа Rive показывают заставку Rive.
- Голосовым службам, кроме системной, нужен свой ключ или модель компании.

**Обратная связь:** nvadeveloper@gmail.com или «Справка → Сообщить о проблеме или предложить идею…» в программе.
