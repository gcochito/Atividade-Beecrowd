# 🐝 Atividade-Beecrowd
## Atividade: 2602 - Select Básico 
<img width="1066" height="309" alt="image" src="https://github.com/user-attachments/assets/71c23520-3964-4a8f-89bf-d5ed3d551497" />

``` sql
SELECT
  name
FROM
  customers
WHERE
  state = 'RS'
```

## Atividade: 2603 - Endereço dos Clientes 
<img width="1078" height="297" alt="image (1)" src="https://github.com/user-attachments/assets/7da8eb4d-f61c-48e3-949d-73583a7bf82a" />

``` sql
SELECT
  name,
  street
FROM
  customers
WHERE
  city = 'Porto Alegre'
```
## Atividade: 2607 - Cidades em Ordem Alfabética
<img width="1081" height="303" alt="image (2)" src="https://github.com/user-attachments/assets/a0c9ab36-2e08-455f-b842-b117126e29f4" />

``` sql
SELECT
  city
FROM
  provinders
ORDER BY city ASC
```
## Atividade: 2604 - Menores que 10 ou Maiores que 100
<img width="1081" height="310" alt="image (3)" src="https://github.com/user-attachments/assets/8a23526d-a7ac-4c6f-9623-c9f41a08260f" />

``` sql
SELECT
  id,
  name
FROM
  products
WHERE
  price < 10 or price > 100
```

## Atividade: 2610 - Valor Médio dos Produtos
<img width="1090" height="303" alt="image (4)" src="https://github.com/user-attachments/assets/10b36269-2a42-456f-bfb4-d14d165240b9" />

``` sql
SELECT
  ROUND (AVG(price), 2)
FROM
  products
```

## Atividade 2618 - Produtos Importados
<img width="1090" height="305" alt="image (5)" src="https://github.com/user-attachments/assets/dcbe4f58-568f-4b83-ab44-59efbe487a23" />

``` sql
SELECT 
  p.name AS name,
  pr.name AS name,
  c.name AS name
FROM products p
JOIN providers pr ON p.id_providers = pr.id
JOIN categories c ON p.id_categories = c.id
WHERE pr.name = 'Sansul SA'
  AND c.name = 'Imported'
```

## Atividade 2608 - Maior e Menor Preço
<img width="1090" height="305" alt="image (6)" src="https://github.com/user-attachments/assets/92c0032a-a927-4973-ba99-80110d38895b" />

``` sql
SELECT 
  MAX(price) AS price,
  MIN(price) AS price
FROM 
  products
```

## Atividade 2615 - Expandindo o Negocio
<img width="1090" height="305" alt="image (7)" src="https://github.com/user-attachments/assets/59b733cf-dba3-4871-bd54-1453d3dc3708" />

``` sql
SELECT 
  city
FROM
  customers
```

## Atividade 2617 - Fornecedor Ajax SA
<img width="1090" height="305" alt="image (8)" src="https://github.com/user-attachments/assets/13bc1598-59aa-420d-ad42-0b477f4fce7c" />

``` sql
SELECT 
  p.name AS product_name,
  pr.name AS provider_name
FROM products p
JOIN providers pr ON p.id_providers = pr.id
WHERE pr.name = 'Ajax SA'
```

## Atividade 2613 - Filmes em Promoção
<img width="1090" height="305" alt="image (9)" src="https://github.com/user-attachments/assets/8f6022a5-b19d-4862-8164-7470f6c32ca9" />

``` sql
SELECT 
  m.id,
  m.name
FROM movies m
JOIN prices p ON m.id_prices = p.id
WHERE p.value < 2.00
```
