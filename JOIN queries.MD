# JOIN queries

1. #### Selezionare tutti gli studenti iscritti al Corso di Laurea in Economia

```sql
SELECT students.* FROM students
JOIN degrees ON students.degree_id = degrees.id
WHERE degrees.name = 'Corso di Laurea in Economia';
```

---

2. #### Selezionare tutti i Corsi di Laurea Magistrale del Dipartimento di Neuroscienze

```sql
SELECT degrees.* FROM degrees
JOIN departments ON degrees.department_id = departments.id
WHERE departments.name = 'Dipartimento di Neuroscienze' AND degrees.level = 'magistrale';
```

---

3. #### Selezionare tutti i corsi in cui insegna Fulvio Amato (id=44)

```sql
SELECT courses.* FROM courses
JOIN course_teacher ON courses.id = course_teacher.course_id
JOIN teachers ON course_teacher.teacher_id = teachers.id
WHERE teachers.id = 44;
```

---

4. #### Selezionare tutti gli studenti con i dati relativi al corso di laurea a cui sono iscritti e il relativo dipartimento, in ordine alfabetico per cognome e nome

```sql
SELECT students.name, students.surname, degrees.name AS corso_laurea, departments.name AS dipartimento
FROM students
JOIN degrees ON students.degree_id = degrees.id
JOIN departments ON degrees.department_id = departments.id
ORDER BY students.surname ASC, students.name ASC;
```

---

5. #### Selezionare tutti i corsi di laurea con i relativi corsi e insegnanti

```sql
SELECT degrees.name AS corso_laurea, courses.name AS corso, teachers.name AS nome_insegnante, teachers.surname AS cognome_insegnante
FROM degrees
JOIN courses ON degrees.id = courses.degree_id
JOIN course_teacher ON courses.id = course_teacher.course_id
JOIN teachers ON course_teacher.teacher_id = teachers.id;
```

---

6. #### Selezionare tutti i docenti che insegnano nel Dipartimento di Matematica (54)

```sql
SELECT DISTINCT teachers.* FROM teachers
JOIN course_teacher ON teachers.id = course_teacher.teacher_id
JOIN courses ON course_teacher.course_id = courses.id
JOIN degrees ON courses.degree_id = degrees.id
JOIN departments ON degrees.department_id = departments.id
WHERE departments.name = 'Dipartimento di Matematica';
```

---

7. #### BONUS: Selezionare per ogni studente il numero di tentativi sostenuti per ogni esame, stampando anche il voto massimo. Successivamente, filtrare i tentativi con voto minimo 18.

```sql
SELECT student_id, exam_id, COUNT(*) AS numero_tentativi, MAX(vote) AS voto_massimo
FROM exam_student
GROUP BY student_id, exam_id
HAVING MAX(vote) >= 18;
```
