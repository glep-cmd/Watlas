# Watlas

Stable остаётся на v0.2.5. В [Beta v0.3.7](versions/v0.3.7.lua) Watlas учитывает направление движения и группы токенов, проверяет достижимость лепестков Bloom и планирует последовательность подходов к звёздам Star Shower.

## Priority Manager

Откройте **Farm Settings → Open Priority Manager**. В старом профиле нажмите **Enable Blue Combo**. Вернуться к прежним настройкам Priority Tokens можно через **Legacy**. В новом профиле Blue Combo уже включён. Правки сохраняются в текущем профиле как Custom. Кнопка ↺ возвращает Blue Combo.

Перетаскивайте строки за правую ручку или используйте стрелки. Меньший номер важнее. При равном номере Watlas выбирает ближайший токен. Other Tokens объединяет всё, что не вынесено в отдельную строку. Удалённые токены возвращаются в эту группу.

**Maintain buff** сохраняет исходный приоритет при нехватке стаков, малом остатке времени или неизвестных данных. При достаточном запасе доступны Collect Last, Ignore и Custom Priority. Для Haste, Blue Boost и Focus исходные пороги составляют 10 стаков и 35% времени. Для Melody и Baby Love учитывается только время.

**Interrupt lower priorities** разрешает токену перехватывать движение. Правило текущей цели определяет, кого она пропускает. Higher Priority допускает только более важные цели. All Except Selected исключает отмеченные цели из этого набора. Selected Tokens Only допускает только отмеченные цели, даже с меньшим приоритетом. У кандидата должен быть включён перехват. Never защищает текущую цель. Пресет No Interruptions отключает все перехваты в менеджере.

Во время движения проверка выполняется каждые 0,15 с. Появление Token Link может вызвать досрочную проверку. За Link разрешено выйти из зоны Farm Under Balloons и временного радиуса цветка в пределах поля. Заданный вручную радиус и опасные зоны учитываются. В рамках одной цепочки Watlas не возвращается к уже прерванному типу токена. Прерванная цель остаётся доступна для следующего выбора. Специальные режимы loot, Combo, RBC и ignoreprio сохраняют прежнюю логику.

Для 12 иконок встроены PNG. При поддержке локальных изображений Watlas кэширует их в папке atlas. Если загрузить локальную картинку не удалось, интерфейс использует Roblox ID. Подбор всегда использует ID токена.

## stable

~~~lua
local r=request({Url="https://api.github.com/repos/glep-cmd/Watlas/contents/stable/Watlas.lua",Method="GET",Headers={Accept="application/vnd.github.raw+json"}})
assert(r.StatusCode==200 and #r.Body>0,"Watlas HTTP "..tostring(r.StatusCode))
assert(loadstring(r.Body,"Watlas"))()
~~~

## beta

~~~lua
local r=request({Url="https://api.github.com/repos/glep-cmd/Watlas/contents/beta/Watlas.lua",Method="GET",Headers={Accept="application/vnd.github.raw+json"}})
assert(r.StatusCode==200 and #r.Body>0,"Watlas HTTP "..tostring(r.StatusCode))
assert(loadstring(r.Body,"Watlas"))()
~~~

## versions/v0.2.2.lua

~~~lua
local r=request({Url="https://api.github.com/repos/glep-cmd/Watlas/contents/versions/v0.2.2.lua",Method="GET",Headers={Accept="application/vnd.github.raw+json"}})
assert(r.StatusCode==200 and #r.Body>0,"Watlas HTTP "..tostring(r.StatusCode))
assert(loadstring(r.Body,"Watlas"))()
~~~

[История изменений](CHANGELOG.md) · [Архив](versions)

Перед запуском проверьте код. Сборки обращаются к внешним сервисам. Некоторые функции могут передавать статистику и адрес вебхука стороннему серверу.
