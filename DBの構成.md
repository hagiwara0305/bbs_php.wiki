## DB名 chat
## テーブル
### chat_table
* id int(11) AUTO_INCREMENT
* user_id int(11)
* comment text utf8_bin
### user
* id int(11) AUTO_INCREMENT
* user_name varchar(255) utf8_bin
* password varchar(255) utf8_bin