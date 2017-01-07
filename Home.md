Welcome to the GoodGamery wiki!

Forum installation instructions:

1. Install phpbb 3.0 (3.1+ will not create the necessary tables)
2. Create the phpbb_topics_ignore table:

    ```
    CREATE TABLE `phpbb_topics_ignore` (
      `topic_id` mediumint(8) unsigned NOT NULL DEFAULT '0',
      `user_id` mediumint(8) unsigned NOT NULL DEFAULT '0',
      KEY `topic_id` (`topic_id`),
      KEY `user_id` (`user_id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin
    ```

3. Define these vars in www/forums/config.php: DB_NAME_MTG DB_USER_MTG DB_PASSWORD_MTG DB_HOST_MTG HS_DEFAULT_IMAGE

    Define these in www/forums/includes/mtg/config.php: DB_NAME_MTG DB_USER_MTG DB_PASSWORD_MTG DB_HOST_MTG HS_DEFAULT_IMAGE DB_TABLE_HEARTHSTONE USE_HS_CACHE HS_API_ENDPOINT HS_MASHAPE_KEY USE_NETRUNNER_CACHE DB_TABLE_NETRUNNER NETRUNNER_API_ENDPOINT NETRUNNER_DEFAULT_IMAGE

4. Copy files in www/forums over phpbb installed files.
5. Configure bbcode to enable card tags (needs detail)