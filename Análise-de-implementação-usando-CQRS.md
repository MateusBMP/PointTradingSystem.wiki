# O CQRS

CQRS refere-se a Command Query Responsability Segregation, design pattern inicialmente descrito por Greg Young[1] e posteriormente por Martin Fowler[2]. Esse pattern é a criação de dois objetos que anteriormente eram apenas um. Geralmente tal objeto é chamado de Model, quando nos referimos a uma arquitetura MVC (Model, View, Controller), mas não necessariamente precisa ser ele em um caso prático. a separação desse objeto se dá pelos métodos que são de leitura de dados (Query) e de mudança de estado (Command). Trazendo para a realidade de um banco de dados, por exemplo, uma query seria um comando SELECT, enquanto um command seria um INSERT, UPDATE ou DELETE.

# Referências:

1. Young Greg. “CQRS, Task Based UIs, Event Sourcing agh!”, on February 16, 2010. Site:http://codebetter.com/gregyoung/2010/02/16/cqrs-task-based-uis-event-sourcing-agh/
2. Fowler Martin. “CQRS”, on July 14, 2011. Site:https://martinfowler.com/bliki/CQRS.html
3. Yifan Zhong, Wei Li, and Jing Wang. 2019. Using Event Sourcing and CQRS to Build a High Performance Point Trading System. In Proceedings of the 2019 5th International Conference on E-Business and Applications (ICEBA 2019). Association for Computing Machinery, New York, NY, USA, 16–19. DOI:https://doi.org/10.1145/3317614.3317632
4. M. Overeem, M. Spoor and S. Jansen, "The dark side of event sourcing: Managing data conversion," 2017 IEEE 24th International Conference on Software Analysis, Evolution and Reengineering (SANER), Klagenfurt, 2017, pp. 193-204, doi: 10.1109/SANER.2017.7884621.
