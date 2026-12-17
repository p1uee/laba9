#Лаба 9. Git
Выполнила: Саввина Мария, ИКС-634

## Ход работы:

Начальная настройка:
логинимся
<img width="577" height="157" alt="Снимок экрана 2026-12-11 084703" src="https://github.com/user-attachments/assets/f02794f9-af9f-401e-a3a8-e3f598b0604a" />

## Оценка 3:

1. используем git status чтобы узнать на какой ветке находимся
2. смотрим как выглядит git log
<img width="846" height="363" alt="Снимок экрана 2026-12-11 064843" src="https://github.com/user-attachments/assets/7dcfbf8b-c233-445a-8e8e-95a369c486d1" />

3. создаем файл sort.c через  и вставляем туда функцию сортировки bubble
<img width="567" height="405" alt="Снимок экрана 2026-12-11 090447" src="https://github.com/user-attachments/assets/9396a51d-608e-4d4d-8f33-97af1d7e1338" />

4. смотрим как выглядит git status
<img width="716" height="190" alt="Снимок экрана 2026-12-11 065351" src="https://github.com/user-attachments/assets/d64d6860-eabd-4547-9000-76984b8e809c" />

5. добавили файл в область stage через git add
6. и снова посмотрели как выглядит git status
<img width="513" height="232" alt="Снимок экрана 2026-12-11 065913" src="https://github.com/user-attachments/assets/197fd6cd-461a-4ab3-a511-6051fa36469e" />

7.  закоммитили файл в репрозиторий через
8.  и посмотрели git status
<img width="535" height="245" alt="Снимок экрана 2026-12-11 070038" src="https://github.com/user-attachments/assets/cbf8a57c-2b9e-4ed0-91d9-33aacdb5e29d" />

9. добавили в файл sort комментарий
<img width="550" height="225" alt="Снимок экрана 2026-12-17 190643" src="https://github.com/user-attachments/assets/dfdf2fbf-a49b-418e-950a-06fd78fd9001" />

10. посмотрели как выглядит git status
<img width="710" height="275" alt="Снимок экрана 2026-12-11 070314" src="https://github.com/user-attachments/assets/a9f0ff1b-dd53-4523-be86-ebe5508946a2" />

11. добавили изменение файла
12. посмотрели git status
<img width="572" height="248" alt="Снимок экрана 2026-12-11 070345" src="https://github.com/user-attachments/assets/10bec673-7a19-4bcb-8359-720a20395e52" />

13. добавили еще один комментарий
<img width="545" height="260" alt="Снимок экрана 2026-12-17 191042" src="https://github.com/user-attachments/assets/ec95a234-3fdb-46c4-ba58-09f7a223b192" />

14. сделали коммит
15. посмотрели статус и журнал
<img width="790" height="317" alt="Снимок экрана 2026-12-11 070536" src="https://github.com/user-attachments/assets/1d687562-36cd-4a1d-8a2f-db7ec743f110" />
<img width="698" height="132" alt="Снимок экрана 2026-12-11 070603" src="https://github.com/user-attachments/assets/29e36e7a-ba14-4bb8-b142-1983696d0add" />

16. добавили в stage и закоммитили последнее изменение
17. запушили на удаленный репо
<img width="687" height="351" alt="Снимок экрана 2026-12-11 070831" src="https://github.com/user-attachments/assets/01cecae7-28f3-44c8-aad2-b201d9b7c18a" />

## Ветки
1. cоздали новую ветку с именем mybranch
2. увидели новую созданную ветку
3. переключились на новую ветку mybranch
4. посмотрели его статус/ при переключении меняется строка с именем текущей ветки
5. вижу статус ветки mybranch
<img width="568" height="302" alt="Снимок экрана 2026-12-11 071043" src="https://github.com/user-attachments/assets/f5e76570-9d4f-46ed-901f-9edfee02d500" />

6. создали файл со своим именем
7. добавили файл и закоммитили
8. посмотрели что ветка указывает на новый коммит 
<img width="913" height="397" alt="Снимок экрана 2026-12-11 071328" src="https://github.com/user-attachments/assets/7391fcdc-0652-47be-82f3-941e78d32ddc" />

9. вернулись к ветке с именем main
10. посмотрели журнал/ при возврате main указатель HEAD указывает на коммит Add second commit to sort.c 
<img width="811" height="230" alt="Снимок экрана 2026-12-11 071448" src="https://github.com/user-attachments/assets/d985b3d8-7a58-443f-94e2-ff1ca77c5586" />

11. создали второй файл и закоммитили
12. увидели что ветка указывает на новый коммит
<img width="916" height="431" alt="Снимок экрана 2026-12-11 071723" src="https://github.com/user-attachments/assets/ff7f34da-ea43-4bdd-882a-923f39100c86" />

13. переключились на ветку mybranch
14. увидели что второй файл пропал
<img width="510" height="147" alt="Снимок экрана 2026-12-11 071922" src="https://github.com/user-attachments/assets/eec8eec7-2bfd-4c65-899d-dd20d8ce5e5d" />

15. посмотрели разницу между двумя ветками
<img width="602" height="302" alt="Снимок экрана 2026-12-11 072007" src="https://github.com/user-attachments/assets/0d31e2ba-2586-4645-8cf4-d1ce44ccb54b" />

16. добавили текстовый документ в ветку mybranch. закоммитили и запушили на удаленный репо ветку mybranch
<img width="926" height="447" alt="Снимок экрана 2026-12-11 072426" src="https://github.com/user-attachments/assets/a91a772e-e7bc-4440-b1ea-120e164e0a83" />

17. убедились что есть две ветки 
<img width="662" height="303" alt="Снимок экрана 2026-12-11 072501" src="https://github.com/user-attachments/assets/c779fb57-818c-46f1-8ae8-e78ce23fb4df" />

## Оценка 4:

1. переключились на ветку mybranch
2. добавили функцию main в sort.c 
<img width="567" height="405" alt="Снимок экрана 2026-12-11 090447" src="https://github.com/user-attachments/assets/01d64d26-94de-4654-ab34-d89e5f3526a4" />

3. посмотрели git diff
<img width="592" height="441" alt="Снимок экрана 2026-12-11 072803" src="https://github.com/user-attachments/assets/761f6b50-abb9-44ff-bae9-021c7d499d22" />

4. пусто
<img width="508" height="62" alt="Снимок экрана 2026-12-11 072834" src="https://github.com/user-attachments/assets/88798eca-d16d-4986-9554-760fc7cf2554" />

5. добавили sorted в файл sort.c
6. посмотрели что вывел git diff/ пустой вывод
7. посмотрели что вывел git diff --staged
<img width="580" height="522" alt="Снимок экрана 2026-12-11 072910" src="https://github.com/user-attachments/assets/d4d944d5-a420-4c74-bb1d-83aadd0e3afe" />

8. удаляем число 0
<img width="583" height="392" alt="Снимок экрана 2026-12-11 073223" src="https://github.com/user-attachments/assets/dab5fd6c-a6a0-4fd5-ab03-68827a37f707" />


9. смотрит что говорит git diff
<img width="601" height="352" alt="Снимок экрана 2026-12-11 073244" src="https://github.com/user-attachments/assets/3f2d3515-5595-4d25-97ea-32ae8b2e94d4" />

10. смотрим что выводит git diff --staged
<img width="687" height="470" alt="Снимок экрана 2026-12-11 073317" src="https://github.com/user-attachments/assets/abde74f2-8730-4339-88d2-b8a125a32c14" />

11. git diff показывает только удаление 0, git diff --staged  показывает старую индексацию с {4, 2, 0}

12. смотрим статус
<img width="771" height="265" alt="Снимок экрана 2026-12-11 073402" src="https://github.com/user-attachments/assets/322e40a5-9187-41a5-935e-40d596b1863d" />

13. отменяем индексацию изменения
14. и снова проверяем статус/ все изменения файла сейчас находятся только в рабочей директории и ждут повторного git add
<img width="731" height="268" alt="Снимок экрана 2026-12-11 073518" src="https://github.com/user-attachments/assets/1a76723c-3c1b-4af0-b8df-fd3b1ce9b948" />

15. индексируем изменение и делаем коммит
16. смотрим как выглядит журнал
<img width="597" height="327" alt="Снимок экрана 2026-12-11 073649" src="https://github.com/user-attachments/assets/c75427dc-2725-4f67-90b5-0351a588648c" />

17. добавили в файл print
<img width="700" height="413" alt="Снимок экрана 2026-12-11 073919" src="https://github.com/user-attachments/assets/eb350c80-001d-40cd-a27d-a7499360459e" />

18. смотрим содержимое sort
<img width="617" height="351" alt="Снимок экрана 2026-12-11 073935" src="https://github.com/user-attachments/assets/f9ed4bab-52d2-4789-8781-c36498607500" />

19. смотрим статус
<img width="757" height="226" alt="Снимок экрана 2026-12-11 073946" src="https://github.com/user-attachments/assets/c1090a6b-698e-42c7-b6ff-738b1a535ea0" />

20. запускаем git restore sort.c
21. смотрим содержимое sort/ print больше нет
<img width="807" height="377" alt="Снимок экрана 2026-12-11 074048" src="https://github.com/user-attachments/assets/d840868a-635c-4a1d-b97b-49b5306e122b" />

22. смотрит статус/ git сообщает что рабочая директория чиста, но локальная ветка опережает удаленную на 1 коммит и его нужно отправить
<img width="641" height="142" alt="Снимок экрана 2026-12-11 074104" src="https://github.com/user-attachments/assets/ba2e353b-1e9e-4c84-9c23-d9572c49e8ef" />

23. запушили на удаленный репо ветку
<img width="707" height="211" alt="Снимок экрана 2026-12-11 074125" src="https://github.com/user-attachments/assets/4cbad97e-5270-405c-8a0e-9ea6a642974b" />

## Ветки и ff-merge

1. создаем файл и проиндексируем, коммитим с сообщением
2. файл сразу создали со словом hello
3. создали ветку с именем feature/uppercase
4. переключились на новую ветку
<img width="912" height="318" alt="Снимок экрана 2026-12-11 080501" src="https://github.com/user-attachments/assets/6914135c-8e51-41f9-aa53-c67f7c377827" />

5. смотрим вывод статуса
<img width="663" height="95" alt="Снимок экрана 2026-12-11 080522" src="https://github.com/user-attachments/assets/59bdc22b-3184-4101-b224-9732c940ad33" />

6. отредактировали файл так, чтобы содержал приветствие на верхнем регистре
7. добавили файл и закоммитили
8. посмотрели вывод git branch
<img width="930" height="282" alt="Снимок экрана 2026-12-11 080838" src="https://github.com/user-attachments/assets/455f6957-030a-4a30-9ecf-23c99d8ab884" />

9. посмотрели вывод git log --oneline --graph --all
<img width="710" height="365" alt="Снимок экрана 2026-12-11 080923" src="https://github.com/user-attachments/assets/ae061a30-50bc-4d76-aa33-8a674e443d32" />

10. переключились на главную ветку
11. посмотрели содержимое файла
<img width="606" height="175" alt="Снимок экрана 2026-12-11 081131" src="https://github.com/user-attachments/assets/62e7d940-fbbc-48ec-bc51-01d19188bbe8" />

12. сравнение веток main и feature/uppercase
<img width="612" height="177" alt="Снимок экрана 2026-12-11 081210" src="https://github.com/user-attachments/assets/95e2b81f-1dc3-4670-9c69-0bb70c6dd6de" />

13. обьединение веток
<img width="531" height="127" alt="Снимок экрана 2026-12-11 081442" src="https://github.com/user-attachments/assets/5c368565-1099-4b5b-a1fc-555b7fc1a0ab" />

14. смотрим содержимое файла/ вышло hello > Hello
<img width="445" height="75" alt="Снимок экрана 2026-12-11 081505" src="https://github.com/user-attachments/assets/2dbcb5a0-e4fc-4804-897f-5aae0d9462c8" />

15. удаляем ветку feature/uppercase
<img width="500" height="77" alt="Снимок экрана 2026-12-11 081712" src="https://github.com/user-attachments/assets/eac37906-b163-4cfe-a628-865caa92c077" />

16. смерживание ветки mybranch в main
<img width="911" height="225" alt="Снимок экрана 2026-12-11 081919" src="https://github.com/user-attachments/assets/6a5c7286-9280-4a46-a9f3-75e8b02c9574" />

17. смотрим историю всех веток в репрозитории
<img width="732" height="296" alt="Снимок экрана 2026-12-11 082329" src="https://github.com/user-attachments/assets/6edeb797-7189-4538-99da-aeaa6794dbc6" />

18. запушили изменения ветки main на удаленное репо
19. запушили документ с результатами моей работы
<img width="712" height="401" alt="Снимок экрана 2026-12-11 082727" src="https://github.com/user-attachments/assets/159c8715-474c-485e-99e7-c50c2b4ea836" />
