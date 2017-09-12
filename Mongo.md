
## mongo 数据备份与恢复

	mongodump --host 192.168.x.x -d <data_base_name> -c <collection_name> --port 27017 --username <user_name> --password <pwd> --out /temp/bkp-2017-09-12

	mongorestore -h 127.0.0.1 -d <data_base_name> /temp/bkp-2017-09-12/<data_base_name>

## php + mongo 分页模糊查询

    $offset = ($currentPage - 1) * $pageSize;
    $queryCondition = [
        '$and' => []
    ];
    foreach ($keywordArray as $keyword) {
        array_push($queryCondition['$and'], ['contentForSearch' => ['$regex' => $keyword, '$options' => 'i']]);
    }

    $totalCount = OnePager2Article::find()->where($queryCondition)->count();
    $articles = OnePager2Article::find()->where($queryCondition)->orderBy(['journalDate' => SORT_DESC, 'createdAt' => SORT_DESC])->offset($offset)->limit($pageSize)->all();