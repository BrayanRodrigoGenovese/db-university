# GROUP BY queries

#### Contare quanti iscritti ci sono stati ogni anno

```sql
SELECT YEAR(enrolment_date) AS anno_iscrizione, COUNT(*) AS numero_iscritti
FROM students
GROUP BY YEAR(enrolment_date);
```

---

#### Contare gli insegnanti che hanno l'ufficio nello stesso edificio

```sql
SELECT office_address, COUNT(*) AS numero_insegnanti
FROM teachers
GROUP BY office_address;
```

---

#### Calcolare la media dei voti di ogni appello d'esame

```sql
SELECT exam_id, AVG(vote) AS media_voti
FROM exam_student
GROUP BY exam_id;
```

---

#### Contare quanti corsi di laurea ci sono per ogni dipartimento

```sql
SELECT department_id, COUNT(*) AS numero_corsi_laurea
FROM degrees
GROUP BY department_id;
```
