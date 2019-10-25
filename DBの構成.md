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

## テーブルのSQL
```
SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";
CREATE TABLE `chat_table` (
  `id` int(11) NOT NULL,
  `user_id` int(11) NOT NULL,
  `comment` text CHARACTER SET utf8 COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
CREATE TABLE `sled_table` (
  `id` int(11) NOT NULL,
  `sled_name` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin NOT NULL,
  `create_at` date NOT NULL,
  `create_user_id` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
CREATE TABLE `user` (
  `id` int(11) NOT NULL,
  `user_name` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL,
  `password` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
INSERT INTO `user` (`id`, `user_name`, `password`) VALUES
(1, 'user', '9526e5a8b675fe57536c458949e6d56dacaac436');
ALTER TABLE `chat_table`
  ADD UNIQUE KEY `id` (`id`);
ALTER TABLE `sled_table`
  ADD PRIMARY KEY (`id`),
  ADD KEY `create_user_id` (`create_user_id`);
ALTER TABLE `user`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `user_name` (`user_name`);
ALTER TABLE `chat_table`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4;
ALTER TABLE `sled_table`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;
ALTER TABLE `user`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=12;
ALTER TABLE `sled_table`
  ADD CONSTRAINT `sled_table_ibfk_1` FOREIGN KEY (`create_user_id`) REFERENCES `user` (`id`);
COMMIT;
```