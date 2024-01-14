Update instructions for v2.2 => Run these SQL queries in PHPMyAdmin:

`ALTER TABLE `comments` CHANGE `comment` `comment` VARCHAR(1000) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL;`
`ALTER TABLE `posts` ADD `slug` VARCHAR(255) NOT NULL AFTER `title`;`
`ALTER TABLE `categories` ADD `slug` VARCHAR(255) NOT NULL AFTER `category`;`
`ALTER TABLE `pages` ADD `slug` VARCHAR(255) NOT NULL AFTER `title`;`
* Execute the upgrade PHP file by visiting: http://yoursite.com/install/upgrade-v2.2.php.    [Replace "yoursite.com"]
* Go to the Admin Panel of phpBlog, open page Menu and update all entries that contain page?name=< number(s) > to page?name=< page_slug >. (Page slugs can be found via PHPMyAdmin, table "pages", column "slug").
* Go to the Admin Panel of phpBlog, open page Menu and update all records that contain ?id= in column Path with ?name= if there are such.