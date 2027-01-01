# Watlas

Stable — v0.2.2. Beta — v0.2.5 с повтором команды движения при остановке в воздухе на Jump и Jump1.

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
