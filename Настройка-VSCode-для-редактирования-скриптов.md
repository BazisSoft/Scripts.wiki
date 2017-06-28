Для установки Visual Studio Code перейдите по ссылке https://code.visualstudio.com/download и выберите загрузку для Windows. После загрузки откройте установщик и следуйте инструкциям по установке.

### <a name="required_components">Необходимые компоненты<a>
Для редактирования и/или отладки скриптов через Visual Studio Code в модуле Базис-Мебельщик вам необходимо установить следующее программное обеспечение:
  * Базис-Мебельщик версии 10 или выше
  * Visual Studio Code версии 1.3.0 или выше (последняя версия доступна по ссылке https://code.visualstudio.com/download)
  * [Microsoft .NET Framework 4.5.2](https://www.microsoft.com/ru-RU/download/details.aspx?id=42643)

Для редактирования скриптов в Visual Studio Code необходимо:
  1. Установить все [Необходимые компоненты](#required_components) и [расширение `bazis-debug`](#extension_installation)
  2. В Visual Studio Code открыть папку со скриптами.

#### Примечание
[Node.js](https://nodejs.org) не является обязательным компонентом для отладки, но рекомендуется к установке во избежание всплывающих предупреждений в Visual Studio Code и для доступа к дополнительным возможностям (например, установке модулей из npm).

# <a name="extension_installation">Установка расширения<a>    
Установить расширение можно двумя способами:
 - Из встроенного в Visual Studio Code маркета.
 - Из пакетного файла `.vsix`

### <a name="extension_installation_market">Установка расширения из маркета<a>
Для установки расширения из маркета выполните следующие действия:
 1. Запустите Visual Studio Code 
 2. Выберите вкладку "Расширения" (Extensions)![exstensions-view](https://code.visualstudio.com/images/extension-gallery_extensions-view-icon.png)
 3. В строке поиска введите `Базис-Отладчик`.
 4. Нажмите кнопку `Установить`.
 Для активации расширения необходимо перезагрузить Visual Studio Code.

![extension_market](https://cloud.githubusercontent.com/assets/9331480/21389649/32c15d8a-c79c-11e6-8b51-922d7a463e41.gif)

### <a name="extension_installation_file">Установка расширения из пакетного файла<a>
Для установки расширения из пакетного файла `.vsix` выполните следующие действия:
 1. Запустите Visual Studio Code 
 2. Выберите вкладку "Расширения" (Extensions)![exstensions-view](https://code.visualstudio.com/images/extension-gallery_extensions-view-icon.png)
 3. Нажмите кнопку "Ещё" (More) ![more](https://cloud.githubusercontent.com/assets/9331480/21340273/e16e455e-c69e-11e6-9f8e-ffb6044d0073.png) 
 4. Выберите пункт "Установка из VSIX".     
 5. В появившемся окне выберите файл расширения и нажмите кнопку "Открыть".   
Для активации расширения необходимо перезагрузить Visual Studio Code.      

# Установка файла определений *d.ts
Для установки (обновления) файлов определений нажмите клавишу <kbd>F1</kbd> и в появившемся списке выберите "Добавить/обновить файлы определений"
![decl](https://user-images.githubusercontent.com/9331480/27633824-d898ed72-5c11-11e7-938f-5a4a6903756f.gif)

В результате, в открытой папке создастся папка `node_modules`, в которой будут хранится файлы определений. В случае, если файлы существовали, они обновятся.

# Примечания
1. Для запуска и отладки скрипта через Visua Studio Code необходимо настроить конфигурационный файл. Подробнее описано на странице "[Отладка скриптов](https://github.com/BazisSoft/Scripts/wiki/Отладка-скриптов)".