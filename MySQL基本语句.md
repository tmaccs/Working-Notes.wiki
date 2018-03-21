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
