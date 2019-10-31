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
-- phpMyAdmin SQL Dump
-- version 4.8.5
-- https://www.phpmyadmin.net/
--
-- Host: 127.0.0.1
-- Generation Time: 
-- サーバのバージョン： 10.1.38-MariaDB
-- PHP Version: 7.3.4

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `chat`
--

-- --------------------------------------------------------

--
-- テーブルの構造 `chat_table`
--

CREATE TABLE `chat_table` (
  `id` int(11) NOT NULL,
  `user_id` int(11) NOT NULL,
  `comment` text CHARACTER SET utf8 COLLATE utf8_bin NOT NULL,
  `sled_id` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- テーブルのデータのダンプ `chat_table`
--

INSERT INTO `chat_table` (`id`, `user_id`, `comment`, `sled_id`) VALUES
(47, 1, '( Ë˜Ï‰Ë˜)ï½½ï¾”ï½§\n', 8),
(48, 1, '&lt;script&gt;&lt;/script&gt;\n', 8);

-- --------------------------------------------------------

--
-- テーブルの構造 `sled_table`
--

CREATE TABLE `sled_table` (
  `id` int(11) NOT NULL,
  `sled_name` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin NOT NULL,
  `create_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `create_user_id` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- テーブルのデータのダンプ `sled_table`
--

INSERT INTO `sled_table` (`id`, `sled_name`, `create_at`, `create_user_id`) VALUES
(8, 'æš‡ã¤ã¶ã—ã«è‰²ã€…ã¨è©±ã—ã¾ã—ã‚‡', '2019-10-30 13:33:38', 1);

-- --------------------------------------------------------

--
-- テーブルの構造 `user`
--

CREATE TABLE `user` (
  `id` int(11) NOT NULL,
  `user_name` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL,
  `password` varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- テーブルのデータのダンプ `user`
--

INSERT INTO `user` (`id`, `user_name`, `password`) VALUES
(1, 'user', '9526e5a8b675fe57536c458949e6d56dacaac436'),
(4, 'admin', '7dd12f3a9afa0282a575b8ef99dea2a0c1becb51'),
(9, 'admin1', '52d6b4ee6dc51c22d184e2089444bcf20bc664bf'),
(10, 'client', 'dd258be91aa6a0f2fb947c7e629fbde3e1850328'),
(11, 'user2', '02786db0e65e76bd8043031f6a6292cbc763d010');

--
-- Indexes for dumped tables
--

--
-- Indexes for table `chat_table`
--
ALTER TABLE `chat_table`
  ADD UNIQUE KEY `id` (`id`),
  ADD KEY `sled_id` (`sled_id`),
  ADD KEY `user_id` (`user_id`);

--
-- Indexes for table `sled_table`
--
ALTER TABLE `sled_table`
  ADD PRIMARY KEY (`id`),
  ADD KEY `create_user_id` (`create_user_id`);

--
-- Indexes for table `user`
--
ALTER TABLE `user`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `user_name` (`user_name`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `chat_table`
--
ALTER TABLE `chat_table`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=49;

--
-- AUTO_INCREMENT for table `sled_table`
--
ALTER TABLE `sled_table`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=9;

--
-- AUTO_INCREMENT for table `user`
--
ALTER TABLE `user`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=12;

--
-- ダンプしたテーブルの制約
--

--
-- テーブルの制約 `chat_table`
--
ALTER TABLE `chat_table`
  ADD CONSTRAINT `chat_table_ibfk_1` FOREIGN KEY (`sled_id`) REFERENCES `sled_table` (`id`),
  ADD CONSTRAINT `chat_table_ibfk_2` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`);

--
-- テーブルの制約 `sled_table`
--
ALTER TABLE `sled_table`
  ADD CONSTRAINT `sled_table_ibfk_1` FOREIGN KEY (`create_user_id`) REFERENCES `user` (`id`);
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

```