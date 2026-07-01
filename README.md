# SQL-9
CREATE TABLE users
(
    id     SERIAL PRIMARY KEY,
    name   VARCHAR(50),
    salary NUMERIC,
    status VARCHAR(20) DEFAULT 'active'
);
INSERT INTO users (name, salary, status)
VALUES ('Gulchapchap', 5000, 'active');
INSERT INTO users
VALUES (DEFAULT, 'Gulbotir', 6000, 'active');

INSERT INTO users (name, salary, status)
VALUES
    ('Jasur', 4500, 'active'),
    ('Malika', 7000, 'pending'),
    ('Olim', 5500, 'inactive');

INSERT INTO users (name, salary)
VALUES ('Jasuroy')
RETURNING id, name, status;
INSERT INTO users (name, salary, status)
SELECT name, salary, status
FROM archive_users
WHERE status = 'active';

UPDATE users
SET salary = 5500
WHERE id = 1;

UPDATE users
SET salary = salary * 1.10
WHERE status = 'active';

UPDATE users u
SET salary = u.salary + (
    SELECT b.bonus_amount
    FROM bonus_list b
    WHERE b.user_id = b.id
    )

WHERE exists(
    SELECT 1 FROM bonus_list b WHERE b.user_id = b.id
          );
DELETE FROM users
WHERE id = 3
RETURNING id, name, salary;

DELETE FROM users
WHERE status = 'inactive'
RETURNING name;

BEGIN;
ROLLBACK;
-- Maosh o'zgarmasdan o'z holidek qoladi.
BEGIN;

UPDATE users SET salary = 6500 WHERE id = 2;
INSERT INTO users (name, salary) VALUES ('Bekzod', 4000);

COMMIT;
BEGIN;

INSERT INTO users (name, salary) VALUES ('Diyor', 3000);
SAVEPOINT nuqta_1; -- Birinchi bekat

INSERT INTO users (name, salary) VALUES ('Xato Ism', -500); -- Maosh minus bo'lib ketdi
ROLLBACK TO nuqta_1; -- Faqat "Xato Ism" qo'shilgan joyni bekor qilamiz

INSERT INTO users (name, salary) VALUES ('Nodir', 3500); -- To'g'ri ma'lumot

COMMIT;
-- Natijada: 'Diyor' va 'Nodir' saqlanadi, 'Xato Ism' esa yo'q bo'lib ketadi.
INSERT INTO users (name, salary, status)
VALUES ('Anvar', 7500, 'active')
ON CONFLICT (name)
DO UPDATE SET
    salary = EXCLUDED.salary,
    status = EXCLUDED.status;

-- JURIYAT QILMANG! 
DELETE FROM users; -- Jadvaldagi BARCHA foydalanuvchilarni o'chirib yuboradi!
