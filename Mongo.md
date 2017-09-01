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