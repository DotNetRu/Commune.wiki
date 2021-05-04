Клиентское приложение DotNetRu Commune работает с репозиторием аудита и его форками через GitHub API. Выполнение действий от имени пользователя требует авторизации. В настоящее время для авторизации пользователя предполагается использование так называемого `personal access token`.

# Предупреждения
`Personal aceess token` должен восприниматься как пароль. Его необходимо хранить в секрете и не допускать попадания в публичный доступ. Владение токеном позволяет совершать действия от имени аккаунта пользователя. Даже если включена 2FA. Даже если нет имени пользователя.

## Занятный факт
Автор этих строк однажды "по запарке" запушил свой токен в публичный репозиторий в открытом виде. Аккаунт не угнали, но github самостоятельно отозвал токен, как скомпрометированный.

# How to
Далее проследует сокращенный перевод инструкции из [официальной документации github](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token). Иллюстрации взяты оттуда же.

## Создание токена
1. [Подтвердите свой адрес электронной почты](https://docs.github.com/en/github/getting-started-with-github/verifying-your-email-address), если до сих пор не сделали это.
2. В правом верхнем углу страницы нажмите на свой аватар, затем в выпадающем меню выберите пункт **Settings**

![account settings](https://docs.github.com/assets/images/help/settings/userbar-account-settings.png)

3. Слева в меню выберите пункт **Developer settings**

![developer settings](https://docs.github.com/assets/images/help/settings/developer-settings.png)

4. Затем опять же в левом меню выберите пункт **Personal access tokens**

![personal access tokens tab](https://docs.github.com/assets/images/help/settings/personal_access_tokens_tab.png)

5. Нажмите на кнопку **Generate new token**

![Generate new token](https://docs.github.com/assets/images/help/settings/generate_new_token.png)

6. Дайте токену хорошее название, которое позволит вспомнить зачем он нужен.

![Describe token purpose](https://docs.github.com/assets/images/help/settings/token_description.png)

7. Далее можно выбрать расширенные права, которые будут ассоциированы с токеном. Для работы DotNetRu Commune утсановите только права в группе **repo**. _Информация будет уточнена_

![Token scopes setting](https://docs.github.com/assets/images/help/settings/token_scopes.gif)

8. И наконец, нажмите кнопку **Generate token**

![Finally generate the token](https://docs.github.com/assets/images/help/settings/generate_token.png)

9. Скопируйте появившийся токен и сохраните в безопасном и надежном месте, например в вашем любимом менеджере паролей KeePass. Повторно github не даст его посмотреть.

![Generated token](https://docs.github.com/assets/images/help/settings/personal_access_tokens.png)

## Отзыв токена
Если токен вам надоел или вы чувствуете, что кто-то еще пользуется им - удалите токен. В разделе из пункта 4 напротив созданного токена нажмите кнопку **Delete**. Теперь ваш аккаунт в безопасности.