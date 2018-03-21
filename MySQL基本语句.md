`/*复制带有万达集团的candidate_work*/`
`CREATE TABLE Doolala_RMS_wanda_test.candidate_work SELECT`
`* `
`FROM`
	`Doolala_RMS_all_Testing.candidate_work `
`WHERE`
	`origin_company_name LIKE '%万达集团%';`
	
`-- 修改表名`
`ALTER TABLE wanda_test RENAME company;`

`-- 一般操作`
`-- 修改表名`
`ALTER table candidate_work CHANGE origin_company_name company_name VARCHAR(256);`
`-- 增加主键、索引`
`ALTER TABLE candidate_work add PRIMARY key(id);`
`ALTER TABLE candidate_work add INDEX(company_name);`
`ALTER TABLE candidate_work add INDEX(company_id);`
`ALTER TABLE candidate_work add INDEX(location);`
`-- 设置自增`
`alter table candidate_work modify id BIGINT(20) auto_increment;`
`SELECT * FROM candidate_work;`
`-- 创建origin_company_name 并从company_name复制数据`
`ALTER table candidate_work ADD origin_company_name VARCHAR(256);`
`UPDATE candidate_work set origin_company_name=company_name;`


`-- 修改company表`
`-- PRIMARY key auto_increment MUl`
`ALTER table company MODIFY id BIGINT(20) PRIMARY KEY auto_increment;`
`ALTER table company add index(name);`

`-- 新建origin_name字段，并从name复制数据`
`ALTER table company add origin_name VARCHAR(256);`
`UPDATE company set origin_name=name;`
`-- 增加duplicated_id和valid 字段`
`ALTER table company add duplicated_id BIGINT(20);`
`ALTER table company add valid TINYINT(4) DEFAULT 1;`