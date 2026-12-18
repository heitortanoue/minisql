# MiniSQL
> **C Assignment for ICC 01 / 2021**

Write a program that reads a line from standard input and interprets it as a "simple query" over TSV files. A TSV file is a plain-text file with tab-separated values, where the first line contains the column headers.

### Example 01:
    select Progs.Sigla, Progs.Nome from Progs where Progs.Nivel = “7”

Should output the acronym (`Sigla`) and name (`Nome`) of all programs with `Nivel = 7`. A query has three parts:

`select` is a list of fields to be printed. Each field consists of the filename, followed by a dot, followed by the column name. Columns are separated by commas.

`from` is the list of files to be read, separated by commas. The `.tsv` extension is assumed.

`where` is a list of comparisons. This clause is optional. Each comparison has the form `File.field = A`, where `A` can be a string or a `File.field` expression. Comparisons are separated by `and`.

### Example 02:
    select Docentes.Nome from Docentes where Docentes.Sexo = "MASCULINO"

Should output the list of male faculty members.

### Example 03:
    select Progs.Programa, Progs.Nome from Progs

Should output the list of all programs with the `Programa` and `Nome` fields.

### Example 04:
    select Progs.Sigla, Docentes.Nome from Progs, Docentes where Progs.Programa = Docentes.CodigodoPPG

Should output the program acronym and faculty member name where `Programa` equals `CodigodoPPG`.

### Example 05:
    select Progs.Sigla, Docentes.Nome, Trabalhos.Autor, Trabalho.Idioma, Docentes.Nacionalidade from Progs, Docentes, Trabalhos where Progs.Nivel = "6" and Progs.Programa =  Docentes.CodigodoPPG and Progs.Programa = Trabalhos.CodigodoPPG and Trabalhos.Orientador = Docentes.Nome

Should output the program acronym, advisor (`Docentes.Nome`), work author, work language, and advisor nationality.
