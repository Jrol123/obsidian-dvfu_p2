# MongoDB and PostgreSQL for ship tracking

## Устный пересказ на английском

How quickly can a tracking service tell us which ships were near a port yesterday? Antonios Makris and his colleagues explored this question by comparing two databases, MongoDB and PostgreSQL. They used PostGIS, an extension that lets PostgreSQL work with geographic data.

The researchers used three months of real data from ships in the Mediterranean Sea. The dataset contained about 146 million records from more than 43,000 vessels. The team tested each database on a cluster of five computers. They ran each query five times and measured the average response time.

PostgreSQL was faster in most tests. For example, it could quickly find the ships that had been in a particular area during a given period. MongoDB did better on one task. When the researchers looked for ships in the area where two regions overlapped, MongoDB was 2.6 times as fast on average.

Indexes also made a big difference. In one test, MongoDB took 134 times as long to answer the same query without an index. As a backend developer, I would use this study to guide a practical decision. Before choosing a database for a tracking service, I would test the queries that its users need most.

## Словарь

Все 15 слов и выражений встречаются в выбранных разделах. Английские примеры составлены для тренировки.

| Слово или выражение     | Перевод в контексте                 | Пример употребления                                                           |
| ----------------------- | ----------------------------------- | ----------------------------------------------------------------------------- |
| dataset                 | набор данных                        | The dataset contains three months of ship positions.                          |
| vessel tracking system  | система отслеживания судов          | A vessel tracking system shows where a ship was last seen.                    |
| packet collision        | коллизия пакетов, наложение передач | A packet collision can prevent a receiver from reading a message.             |
| spatio-temporal queries | пространственно-временные запросы   | Spatio-temporal queries can tell us which ships were near a port at noon.     |
| response time           | время отклика                       | We measured the response time of the same query five times.                   |
| 5-node cluster          | кластер из пяти узлов               | Each database ran on a 5-node cluster.                                        |
| index size              | размер индекса                      | The index size matters when memory is limited.                                |
| timestamp               | метка времени                       | Each position has a timestamp, so we know when it was recorded.               |
| geospatial queries      | запросы по географическим данным    | We use geospatial queries to find ships within five miles of a port.          |
| warm-up phase           | этап прогрева                       | During the warm-up phase, the team ran queries to load the index into memory. |
| time intervals          | временные интервалы                 | We searched the same area over ten different time intervals.                  |
| spatial proximity       | пространственная близость           | The service checks the spatial proximity of two vessels.                      |
| indexing                | индексирование                      | Indexing the coordinates reduced the time needed to find nearby ships.        |
| collection scan         | полный просмотр коллекции           | During a collection scan, MongoDB checks every document in the collection.    |
| search tree             | дерево поиска                       | The database follows a path through the search tree to find a row.            |

Источник пересказа и лексики — A. Makris и соавт., *GeoInformatica*, 2021, разделы 4.1 и 5. [Англоязычная статья](https://doi.org/10.1007/s10707-020-00407-w)
