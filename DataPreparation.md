1. Data Preparation
```
BEGIN
    EXECUTE IMMEDIATE 'DROP TABLE books PURGE';
EXCEPTION
    WHEN OTHERS THEN
        IF SQLCODE != -942 THEN
            RAISE;
        END IF;
END;
/
```
```
CREATE TABLE books (
    book_id    NUMBER PRIMARY KEY,
    title      VARCHAR2(100) NOT NULL,
    author     VARCHAR2(80)  NOT NULL,
    genre      VARCHAR2(40)  NOT NULL,
    price      NUMBER(8,2)   NOT NULL,
    created_at DATE          NOT NULL
);
```
```
CREATE INDEX idx_books_genre ON books (genre);
```

2. Generate Data for experiments
```
INSERT INTO books (book_id, title, author, genre, price, created_at)
SELECT
    LEVEL,
    'Book ' || LEVEL,
    'Author ' || MOD(LEVEL, 100),
    CASE MOD(LEVEL, 5)
        WHEN 0 THEN 'Fiction'
        WHEN 1 THEN 'Non-Fiction'
        WHEN 2 THEN 'Science'
        WHEN 3 THEN 'History'
        ELSE 'Technology'
    END,
    ROUND(DBMS_RANDOM.VALUE(10, 200), 2),
    SYSDATE - MOD(LEVEL, 365)
FROM dual
CONNECT BY LEVEL <= 1000;
```
```
COMMIT;
```
```
SELECT COUNT(*) FROM books;
```

3. Check the synthetic data
```
SELECT COUNT(*) AS rows_before
FROM books;
```
```
SELECT ROUND(SUM(price), 2) AS sum_before
FROM books;
```