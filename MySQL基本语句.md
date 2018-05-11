/*复制带有万达集团的candidate_work*/<br>
`CREATE TABLE Doolala_RMS_wanda_test.candidate_work SELECT`<br>
`FROM`<br>
	`Doolala_RMS_all_Testing.candidate_work`<br> 
`WHERE`<br>
	`origin_company_name LIKE '%万达集团%'`;<br>

-- 修改表名<br>
`ALTER TABLE wanda_test RENAME company;`<br>
-- 一般操作<br>
-- 修改表名<br>
ALTER table candidate_work CHANGE origin_company_name company_name VARCHAR(256);<br>
-- 增加主键、索引<br>
ALTER TABLE candidate_work add PRIMARY key(id);<br>
ALTER TABLE candidate_work add INDEX(company_name);<br>
ALTER TABLE candidate_work add INDEX(company_id);<br>
ALTER TABLE candidate_work add INDEX(location);<br>
-- 设置自增<br>
alter table candidate_work modify id BIGINT(20) auto_increment;<br>
SELECT * FROM candidate_work;<br>

-- 创建origin_company_name 并从company_name复制数据<br>
ALTER table candidate_work ADD origin_company_name VARCHAR(256);<br>
UPDATE candidate_work set origin_company_name=company_name;<br>

-- 修改company表<br>
-- PRIMARY key auto_increment MUl<br>
ALTER table company MODIFY id BIGINT(20) PRIMARY KEY auto_increment;<br>
ALTER table company add index(name);<br>

-- 新建origin_name字段，并从name复制数据<br>
ALTER table company add origin_name VARCHAR(256);<br>
UPDATE company set origin_name=name;<br>
-- 增加duplicated_id和valid 字段<br>
ALTER table company add duplicated_id BIGINT(20);<br>
ALTER table company add valid TINYINT(4) DEFAULT 1;<br>
ALTER table company add index(origin_name);<br>

-- 复杂的四表联查<br>
`select cpcpl.action_time as 'flush_time' ,`<br>
`cu.name,`<br>
`cpcpl.handler_id,`<br>
`company.name,`<br>
`cpcp.project_id,`<br>
`cpcpl.pre_phase_type,`<br>
`cpcpl.current_phase_type,`<br>
`"日志" as "comment_type"`<br>

`from css_project_candidate_phase_log as cpcpl`<br>
`join css_user as cu on cu.id = cpcpl.handler_id `<br>
`join css_project_candidate_phase as cpcp on cpcpl.p_c_pair_id = cpcp.id`<br>
`join css_project as cp on cp.id = cpcp.project_id`<br>
`join company on cp.company_id = company.id`<br>
`where cpcp.candidate_id = 15`<br>