# DML in PostgreSQL

DML bedeutet „Data Manipulation Language“. Damit fügt man Daten in Tabellen ein, ändert sie oder löscht sie. Diese Zusammenfassung behandelt `INSERT`, `UPDATE` und `DELETE` anhand der Beispiele aus der PostgreSQL-Dokumentation.

## Daten einfügen: INSERT

Mit `INSERT` wird eine neue Zeile in eine Tabelle eingefügt. Die PostgreSQL-Dokumentation verwendet dafür die Tabelle `products` mit den Spalten `product_no`, `name` und `price`.

### Eine Zeile einfügen

```sql
INSERT INTO products VALUES (1, 'Cheese', 9.99);
```

Die Werte werden hier in der Reihenfolge der Tabellenspalten angegeben. Sicherer und klarer ist es, die Spaltennamen ausdrücklich zu nennen:

```sql
INSERT INTO products (product_no, name, price)
VALUES (1, 'Cheese', 9.99);
```

Die Reihenfolge der Spaltennamen kann auch anders sein. Die Werte müssen dann zur angegebenen Reihenfolge passen:

```sql
INSERT INTO products (name, price, product_no)
VALUES ('Cheese', 9.99, 1);
```

### Standardwerte verwenden

Wenn eine Spalte nicht angegeben wird, erhält sie ihren Standardwert. Im Beispiel wird `price` ausgelassen:

```sql
INSERT INTO products (product_no, name)
VALUES (1, 'Cheese');
```

Man kann den Standardwert auch ausdrücklich anfordern:

```sql
INSERT INTO products (product_no, name, price)
VALUES (1, 'Cheese', DEFAULT);
```

Oder man kann eine ganze Zeile aus Standardwerten einfügen:

```sql
INSERT INTO products DEFAULT VALUES;
```

### Mehrere Zeilen einfügen

```sql
INSERT INTO products (product_no, name, price) VALUES
    (1, 'Cheese', 9.99),
    (2, 'Bread', 1.99),
    (3, 'Milk', 2.99);
```

Man kann Daten auch mit einer Abfrage aus einer anderen Tabelle übernehmen:

```sql
INSERT INTO products (product_no, name, price)
SELECT product_no, name, price
FROM new_products
WHERE release_date = 'today';
```

## Daten aktualisieren: UPDATE

Mit `UPDATE` werden Werte in bereits vorhandenen Zeilen geändert. `SET` legt die neuen Werte fest. `WHERE` wählt aus, welche Zeilen geändert werden.

Dieses Beispiel setzt den Preis aller Produkte mit einem bisherigen Preis von 5 auf 10:

```sql
UPDATE products
SET price = 10
WHERE price = 5;
```

Ein neuer Wert kann aus dem vorhandenen Wert berechnet werden. Hier wird der Preis aller Produkte um 10 Prozent erhöht:

```sql
UPDATE products
SET price = price * 1.10;
```

Weil dieses Beispiel kein `WHERE` hat, werden alle Zeilen aktualisiert.

Mit einem Befehl lassen sich mehrere Spalten ändern:

```sql
UPDATE mytable
SET a = 5, b = 3, c = 1
WHERE a > 0;
```

## Daten löschen: DELETE

Mit `DELETE` werden ganze Zeilen entfernt. Die Bedingung in `WHERE` legt fest, welche Zeilen gelöscht werden. Dieses Beispiel löscht alle Produkte, deren Preis 10 beträgt:

```sql
DELETE FROM products
WHERE price = 10;
```

Ohne `WHERE` werden alle Zeilen der Tabelle gelöscht:

```sql
DELETE FROM products;
```

## Merksätze

- `INSERT` fügt neue Zeilen ein. Spaltennamen helfen dabei, die Werte eindeutig zuzuordnen.
- `UPDATE` ändert Werte vorhandener Zeilen. Ohne `WHERE` werden alle Zeilen geändert.
- `DELETE` entfernt ganze Zeilen. Ohne `WHERE` werden alle Zeilen gelöscht.
- Beim `INSERT` können Spalten ausgelassen werden, damit ihre Standardwerte eingesetzt werden.

## Quellen

- [Daten einfügen – PostgreSQL-Dokumentation](https://www.postgresql.org/docs/current/dml-insert.html)
- [Daten aktualisieren – PostgreSQL-Dokumentation](https://www.postgresql.org/docs/current/dml-update.html)
- [Daten löschen – PostgreSQL-Dokumentation](https://www.postgresql.org/docs/current/dml-delete.html)
