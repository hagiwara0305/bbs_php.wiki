## DB名 chat
## ユーザ
```
GRANT ALL PRIVILEGES ON *.* TO 'user'@'user' IDENTIFIED BY PASSWORD '*D5D9F81F5542DE067FFF5FF7A4CA4BDD322C578F' WITH GRANT OPTION;
```
## テーブルのSQL
```
SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";
CREATE TABLE `chat_table` (
  `id` int(11) NOT NULL,
  `user_id` int(11) NOT NULL,
  `comment` text CHARACTER SET utf8 COLLATE utf8_bin NOT NULL,
  `sled_id` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
CREATE TABLE `sled_table` (
  `id` int(11) NOT NULL,
  `sled_name` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin NOT NULL,
  `create_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `create_user_id` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
CREATE TABLE `user` (
  `id` int(11) NOT NULL,
  `user_name` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL,
  `password` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL,
  `nickname` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
INSERT INTO `user` (`id`, `user_name`, `password`, `nickname`) VALUES
(1, 'user', '9526e5a8b675fe57536c458949e6d56dacaac436', 'user'),
(2, 'admin', '7dd12f3a9afa0282a575b8ef99dea2a0c1becb51', 'admin');
ALTER TABLE `chat_table`
  ADD UNIQUE KEY `id` (`id`),
  ADD KEY `sled_id` (`sled_id`),
  ADD KEY `user_id` (`user_id`);
ALTER TABLE `sled_table`
  ADD PRIMARY KEY (`id`),
  ADD KEY `create_user_id` (`create_user_id`);
ALTER TABLE `user`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `user_name` (`user_name`);
ALTER TABLE `chat_table`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=88;
ALTER TABLE `sled_table`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=10;
ALTER TABLE `user`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=39;
ALTER TABLE `chat_table`
  ADD CONSTRAINT `chat_table_ibfk_1` FOREIGN KEY (`sled_id`) REFERENCES `sled_table` (`id`),
  ADD CONSTRAINT `chat_table_ibfk_2` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`);
ALTER TABLE `sled_table`
  ADD CONSTRAINT `sled_table_ibfk_1` FOREIGN KEY (`create_user_id`) REFERENCES `user` (`id`);
COMMIT;

```