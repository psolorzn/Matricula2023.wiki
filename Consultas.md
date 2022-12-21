## Consultas MySql

> `select a.codmod, b.ie, c.nivel, count(a.codmod) as cantidad from msolicitudes a JOIN matri01 b ON a.codmod = b.codmod join niveles c on b.nivel = c.idnivel group by a.codmod having count(a.codmod)>0`

> `select a.codmod, a.grado, sum(a.vacantes) as cantidad from matri03 a group by a.grado having count(a.vacantes)>0`

> `select c.nivel, a.codmod, b.ie, a.grado, sum(a.vacantes) as vacantes from matri03 a join matri01 b on a.codmod = b.codmod join niveles c on b.nivel = c.idnivel group by a.codmod+a.grado having count(a.vacantes)>0`
