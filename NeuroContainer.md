### NeuroContainer
Хранит список NueroLay

Получает на вход список Точек, возвращает строку/массив с коээфицентами линейной/квадратичной функции

По умолчанию содержит два слоя:
* SensorLay
* SumLay

### Описание методов
* void add(NeuroLay lay, int pos) - Добавляет слой на указннаю позицию
* Lookup<int, object> run(Lookup<int, object> groupings) - Запускает вычисление нейронной сети
* void Save() - Сохраняет веса в файл
* void Load() - Загружает веса из файла