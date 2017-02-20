Database -  - -- - - 

CREATE TABLE `users` (
  `user_id` int(27) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `name` int(255) NOT NULL,
  `emal` int(255) NOT NULL
) ENGINE='InnoDB';


CREATE TABLE `task` (
  `id` int(27) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `name` int(255) NOT NULL,
  `description` int(255) NOT NULL,
  `created_date` datetime NOT NULL,
  `added_by` int(27) NOT NULL,
  `selected_by` int(27) NOT NULL,
  `completed` datetime NOT NULL,
  FOREIGN KEY (`added_by`) REFERENCES `users` (`user_id`),
  FOREIGN KEY (`selected_by`) REFERENCES `users` (`user_id`)
) ENGINE='InnoDB';


ALTER TABLE `users`
CHANGE `user_id` `id` int(27) NOT NULL AUTO_INCREMENT FIRST;