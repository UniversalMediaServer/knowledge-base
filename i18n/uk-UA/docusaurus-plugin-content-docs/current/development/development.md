# Розробка

У цьому документі роз'яснюється, як вносити та застосовувати власні зміни.

## Копіювання коду на ваш комп’ютер

GitHub значно спрощує розробникам створення відгалужень власних версій офіційних вихідних кодів UMS для додавання їхніх удосконалень або додаткових функцій. GitHub дозволяє надсилати такі зміни у вигляді «Pull Requests» офіційній команді розробників UMS.

- [Налаштуйте свій комп'ютер для розробки на платформі GitHub](https://support.github.com/)

- Перейдіть до [репозиторію UMS на GitHub](https://github.com/universalmediaserver/universalmediaserver) і натисніть кнопку `Fork` праворуч угорі.

- Скопіюйте новий репозиторій GitHub на свій комп'ютер. URL-адресу копії можна переглянути
  на головній сторінці вашого репозиторію. Вона повинна виглядати приблизно так
  (замініть YOURNAME на ваше справжнє ім’я в GitHub):

        git clone git@github.com:YOURNAME/universalmediaserver.git YOURNAME

Тепер на вашому локальному комп’ютері є новий репозиторій.

## Розробка за допомогою IDE

### [VS Code](https://code.visualstudio.com/)

Ми рекомендуємо цей редактор, оскільки він чудово справляється як з Java, так і з TypeScript – нашими двома основними мовами програмування.

#### Сервер Java

Відкривши код, ви, ймовірно, побачите кілька рекомендацій щодо розширень, які варто встановити, наприклад, `Extension Pack for Java`. Встановіть його/їх.
Після його встановлення та налаштування ви можете запустити сервер Java, натиснувши у верхній частині вікна `Run → Start Debugging`, а також перезапустити його за допомогою `Run → Restart Debugging`. Виконання цих команд має відбутися протягом 1 секунди, що забезпечує швидкий хід розробки.

#### Інтерфейси веббраузерів

Якщо ви бажаєте внести зміни в інтерфейси наших веббраузерів, вам також потрібно буде розгорнути сервер React, який буде відповідати за компіляцію та обслуговування коду TypeScript.

У VS Code можете перейти до `Command Palette`, відфільтрувати за `Debug: Select and Start Debugging` та обрати `Launch web interface`. Він автоматично оновлюватиме усі зміни, які ви вноситимете у файли React.

With the Java server running, open a terminal in the `react-client` folder and run `npm i` to install the dependencies. Then run the command for the interface you want to work on:

- `npm run dev` starts the web settings interface.
- `npm run dev:player` starts the web player.

Each command opens the interface in your browser and reloads it when you edit the React files.

### [Eclipse](http://www.eclipse.org/downloads/)

- Встановіть доповнення m2e для Eclipse (http://eclipse.org/m2e/)

- Встановіть доповнення EGit для Eclipse (http://eclipse.org/egit/)

- У Eclipse виберіть меню «Window → Show View → Git Repositories». Потім
  оберіть «Window → Navigation → Show View Menu», скористайтесь «Add a Repository».
  Виберіть каталог, у який ви клонували репозиторій, і натисніть кнопку
  «Search». Вкажіть на ваше відгалуження репозиторію та натисніть «ОК».
  Як результат, він мусить зʼявитися у поданні репозиторіїв Git Repositories.

- Клацніть правою кнопкою миші на репозиторії та виберіть у меню пункт «Import Maven
  Projects». Оберіть проєкт «/pom.xml» та натисніть «Finish».

  Примітка: якщо проєкт із такою самою назвою вже існує, натисніть «Advanced» та
  встановіть для параметра «Name template» значення `[artifactId]-YOURNAME` (де замість YOURNAME вкажіть
  ваше ім’я користувача на GitHub). Далі тисніть кнопку «Finish».

Тепер ви бачите вихідні коди в Eclipse, але в проєкті все ще відсутня властивість «Git». Іншими словами, він ще не прив’язаний до локального репозиторію. Це означає, що на цю мить ви ще не можете виконувати жодних дій Git із Eclipse. Додайте відсутнє сполучення, надавши доступ до проєкту:

- Клацніть правою кнопкою миші на щойно створеному проєкті та виберіть
  меню «Team → Share Project...». Виберіть «Git» і натисніть «Далі →».
  Встановіть прапорець «Use or create repository in parent folder of project»
  та переконайтеся, що потрібний проєкт вибрано. Далі тисніть кнопку «Finish».

Упевніться, що ваш проєкт тепер перебуває під контролем Git. Клацніть правою кнопкою миші на проєкті, і в розділі «Team» ви побачите всі варіанти роботи з Git.

Ви можете зібрати UMS за допомогою Eclipse:

- Створіть нову конфігурацію запуску в меню «Run → Run Configurations...», клацніть
  правою кнопкою миші на «Maven Build», оберіть «New», назва: `Build UMS`, цілі: `package`. Select the tab "JRE" and add the VM argument
  `-Xmx1500m`. Наостанок натисніть кнопку «Apply».

Під час розробки вам, ймовірно, знадобиться запускати UMS з Eclipse. Ось як це можна робити:

- Створіть нову конфігурацію запуску в меню «Run → Run Configurations...», клацніть
  правою кнопкою миші на «Maven Build», виберіть «New», назва: `Run UMS`, базовий
  каталог: `${project_loc}`, цілі: «test», профілі: `run-from-eclipse`.
  Select the tab "JRE" and add the VM argument `-Xmx1500m`.
  Наостанок натисніть кнопку «Apply».

Тепер ви готові розпочати розробку!

Коли ви будете задоволені своїми змінами, ви зможете зафіксувати їх у власному локальному репозиторії з Eclipse, натиснувши праву кнопку миші та вибравши «Team → Commit...».

Коли ви переконалися в правильності своїх правок і вирішили опублікувати їх у своєму репозиторії на GitHub, потрібно натиснути праву кнопку миші на проєкті та вибрати «Team → Push to Upstream».

## Доповнення нашого коду вашими змінами

Якщо ви бажаєте долучитися до проєкту UMS, ви можете надіслати запит через «Pull Request» до команди розробників. Відвідайте [Creating a Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request), щоби дізнатися більше.