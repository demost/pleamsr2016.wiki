

## Understanding the Exception Handling Strategies of Java Libraries: An Empirical Study ##

****

### Authors ###


*Demóstenes Sena* (*demostenes.sena@ifrn.edu.br*) - Federal Institute of Education, Science and Technology of Rio Grande do Norte - Brazil

*Roberta Coelho* and *Uirá Kulesza* - Federal University of Rio Grande do Norte (UFRN) / Informatics and Applied Mathematics Department (DIMAp) - Brazil

*Rodrigo Bonifácio* - University of Brasilia (UnB) / Department of Computer Science - Brazil

****

### Abstract (MSR 2016) ###


This paper presents an empirical study whose goal is to investigate the exception handling strategies adopted by Java libraries. In this study, exception flow analysis is used in combination with manual inspections in order: (i) to characterize the exception handling strategies of existing Java libraries from the perspective of their users; and (ii) to identify exception handling anti-patterns. We extended an existing static analysis tool to identify exception flows and handler actions of 656 Java libraries selected from 145 categories in the Maven central repository. The study findings suggest a current trend of a high number of uncaught undocumented runtime exceptions (i.e., @throws in javadoc) and Unintended Handler problem. Moreover, we could also identify a considerable number of occurrences of exception handling anti-patterns (e.g. Catch and Ignore). We have also analyzed 647 bug issues of the 7 most popular libraries and identified that 20.71% of them are exception bugs related to the problems of the exception strategies and anti-patterns identified in our study. The analyses performed in the study points to the need of better tools to support the understanding of the exception handling behavior of libraries.

*****

### Subjects ###

###### List of analyzed libraries [[libraries.csv](https://github.com/demost/pleamsr2016/blob/master/libraries.csv)]

### Data Analysis ###

###### Exception Flow Analysis [[data-flow.xlsx](https://github.com/demost/pleamsr2016/blob/master/data-flow.xlsx)]

###### Javadoc (documented uncaught runtime exception) [[javadoc.xlsx](https://github.com/demost/pleamsr2016/blob/master/javadoc.xlsx)]

###### Handler Action Analysis [[handler-actions.xlsx](https://github.com/demost/pleamsr2016/blob/master/handler-actions.xlsx)]

###### Issues Analysis [[reported-issues.txt](https://github.com/demost/pleamsr2016/blob/master/reported-issues.txt)]


****