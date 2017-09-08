# 检查cluster健康状态（green, yellow, red）
	curl -XGET "http://localhost:9200/_cluster/health"

# 获得集群上的nodes列表 
	curl -XGET "http://localhost:9200/_cat/nodes"

# 列出所有的index
	curl -XGET "http://localhost:9200/_cat/indices?v&pretty"

# 新建索引
	curl -XPUT "http://localhost:9200/customer?pretty&pretty"

	curl -XGET "http://localhost:9200/_nodes/process\?pretty"

# 插入数据
	curl -XPUT "http://localhost:9200/customer/external/1?pretty&pretty" -H 'Content-Type: application/json' -d'
	{
	  "name": "Abel Li"
	}'

# 查询数据
	curl -XGET "http://localhost:9200/customer/external/1?pretty&pretty"

# 删除索引
	curl -XDELETE "http://localhost:9200/customer?pretty&pretty"



# 检查文档是否存在
	curl -XHEAD "http://localhost:9200/augmarketing/onePager2Article/1"

	curl -XGET "http://localhost:9200/website/blog/124"

# 更新整个文档(覆盖原来的)
	curl -XPUT "http://localhost:9200/website/blog/123" -H 'Content-Type: application/json' -d'
	{
	  "title": "My first blog entry",
	  "text":  "I am starting to get the hang of this...",
	  "date":  "2014/01/02"
	}'


	curl -XPUT "http://localhost:9200/website/blog/127/_create" -H 'Content-Type: application/json' -d'
	{
	  "name": "Abel18"
	}'


	curl -XPUT "http://localhost:9200/megacorp/employee/1?pretty" -H 'Content-Type: application/json' -d'
	{
	    "first_name" : "John",
	    "last_name" :  "Smith",
	    "age" :        25,
	    "about" :      "I love to go rock climbing",
	    "interests": [ "sports", "music" ]
	}'
	curl -XPUT "http://localhost:9200/megacorp/employee/2?pretty" -H 'Content-Type: application/json' -d'
	{
	    "first_name" :  "Jane",
	    "last_name" :   "Smith",
	    "age" :         32,
	    "about" :       "I like to collect rock albums",
	    "interests":  [ "music" ]
	}'
	curl -XPUT "http://localhost:9200/megacorp/employee/3?pretty" -H 'Content-Type: application/json' -d'
	{
	    "first_name" :  "Douglas",
	    "last_name" :   "Fir",
	    "age" :         35,
	    "about":        "I like to build cabinets",
	    "interests":  [ "forestry" ]
	}'




# 查询 

# 在所有的索引中搜索所有的类型
	curl -XGET "http://localhost:9200/_search"

# 在 website 索引中搜索所有的类型
	curl -XGET "http://localhost:9200/website/_search"

# 查询在 blog 类型中 name 字段为  Abel 的所有文档：
	curl -XGET "http://localhost:9200/_all/blog/_search?q=name:Abel&pretty"

# 包含 Abel 的所有文档
	curl -XGET "http://localhost:9200/_search?q=Abel&pretty"

# 使用查询表达式搜索
	curl -XGET "http://localhost:9200/megacorp/employee/_search?pretty" -H 'Content-Type: application/json' -d'
	{
	    "query" : {
		"match" : {
		    "last_name" : "Smith"
		}
	    }
	}'

# range 过滤器(where)
	curl -XGET "http://localhost:9200/megacorp/employee/_search?pretty" -H 'Content-Type: application/json' -d'
	{
	    "query" : {
		"bool": {
		    "must": {
		        "match" : {
		            "last_name" : "smith" 
		        }
		    },
		    "filter": {
		        "range" : {
		            "age" : { "gt" : 30 } 
		        }
		    }
		}
	    }
	}'

# 模糊查询"rock climbing"匹配rock 和 climbing， 结果默认按照相关性得分排序  
	curl -XGET "http://localhost:9200/megacorp/employee/_search?pretty" -H 'Content-Type: application/json' -d'
	{
	    "query" : {
		"match" : {
		    "about" : "rock climbing"
		}
	    }
	}'

# 精确搜索"rock climbing"
	curl -XGET "http://localhost:9200/megacorp/employee/_search?pretty" -H 'Content-Type: application/json' -d'
	{
	    "query" : {
		"match_phrase" : {
		    "about" : "rock climbing"
		}
	    }
	}'

# 分析 & 聚合
	curl -XGET "http://localhost:9200/megacorp/employee/_search" -H 'Content-Type: application/json' -d'
	{
	    "aggs" : {
		"all_interests" : {
		    "terms" : { "field" : "interests" },
		    "aggs" : {
		        "avg_age" : {
		            "avg" : { "field" : "age" }
		        }
		    }
		}
	    }
	}'

# 分页 size 显示应该返回的结果数量，默认是 10
# from 显示应该跳过的初始结果数量，默认是 0
	curl -XGET "http://localhost:9200/_search?size=5&pretty"
	curl -XGET "http://localhost:9200/_search?size=5&from=5&pretty"
	curl -XGET "http://localhost:9200/_search?size=5&from=15&pretty"







# 列出所有的index
curl -XGET "http://localhost:9200/_cat/indices?v&pretty"

# 新建索引
curl -XPUT "http://localhost:9200/augmarketing?pretty&pretty"

# 插入数据
curl -XPUT "http://localhost:9200/augmarketing/onePager2Article/59635d45f0e72f3c62000077?pretty&pretty" -H 'Content-Type: application/json' -d'
{
    "id" : "59635d45f0e72f3c62000077",
    "title" : "t",
    "description" : "t",
    "path" : "/59631f4df0e72f2454000097/59631f3df0e72f2454000095/59635d45f0e72f3c62000075",
    "entry" : "article.html",
    "contentForSearch" : "t-t--xxxxxxxxxxxxx-",
    "contentForEdit" : [ 
        {
            "blockName" : "文本块",
            "blockType" : "content-block",
            "isEdit" : false,
            "content" : `"<h1>xxxxxxxxxxxxx</h1>"`
        }
    ],
    "previewImgPath" : null,
    "mobilePreviewImgPath" : null,
    "resourcesPath" : null,
    "resources" : null,
    "onePagerId" : "59631f4df0e72f2454000097",
    "journalDate" : 20170713,
    "categoryId" : "59631f3df0e72f2454000095",
    "categoryName" : "cat_001aaa",
    "tags" : [ 
        "596337dee2cda7ba4c8b45a8", 
        "59633be0e2cda7b0778b4584"
    ],
    "status" : "SUBMITTED",
    "isEditFlag" : 0,
    "isDeleted" : 0,
    "submitId" : "59635d45f0e72f3c62000075",
    "createdAt" : "2017-07-10T10:56:05.000Z",
    "createdBy" : "18@qq.com",
    "lastUpdatedAt" : "2017-07-10T11:10:26.000Z",
    "lastUpdatedBy" : "18@qq.com"
}'

# 查看字段类型
curl -XGET "http://localhost:9200/augmarketing/onePager2Article/_mapping"

curl -XGET "http://localhost:9200/augmarketing/onePager2Article/_search"

curl -XGET "http://localhost:9200/augmarketing/onePager2Article/_search?q=title:t&pretty"

curl -XGET "http://localhost:9200/augmarketing/onePager2Article/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query" : {
      "match" : {
          "tags": "59635d45f0e72f3c62000077"
      }
  }
}'

# 多条件查询 & 嵌套查询 
curl -XGET "http://localhost:9200/augmarketing/onePager2Article/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query": {
    "bool": {
      "must":     [
                  { "match": { "title": "t" }},
                  { "match": { "contentForEdit.blockType": "content-block"}}
      ],
      "must_not": { "match": { "title": "lazy"  }},
      "should": [
                  { "match": { "contentForSearch": "t-t--xxxxxxxxxxxxx-" }},
                  { "match": { "title": "t"   }}
      ]
    }
  }
}'

# 排序 
curl -XGET "http://localhost:9200/augmarketing/onePager2Article/_search?pretty" -H 'Content-Type: application/json' -d'
{
    "sort": { "journalDate": { "order": "asc" }}
}'

# 创建表，自定义类型 
curl -XPUT "http://localhost:9200/augmarketing/onePager2Journal/_mapping" -H 'Content-Type: application/json' -d'
{
  "properties": {
    "id": {
      "type": "text" 
    },
    "title": {
      "type": "text" 
    },
    "journalDate": {
      "type": "long" 
    },
    "createdBy": {
      "type": "text" 
    },
    "createdAt": {
      "type": "date" 
    },
    "testBoolean": {
      "type": "boolean" 
    }
  }
}'

curl -XGET "http://localhost:9200/augmarketing/onePager2Journal/_mapping"



curl -XGET "http://localhost:9200/augmarketing/onePager2Article/_search"

curl -XGET "http://localhost:9200/augmarketing/onePager2Article/_search?pretty" -H 'Content-Type: application/json' -d'
{
  "query" : {
      "match" : {
          "contentForSearch": "businessesded"
      }
  },
    "highlight": {
        "pre_tags" : ["<span class=\"style\">"],
        "post_tags" : ["</span>"],
        "fields" : {
            "contentForSearch" : {}
        }
  },
  "sort": { 
    "journalDate": { "order": "desc" },
    "_score": { "order": "desc" }
  }
}'

# Update
curl -XPOST "http://localhost:9200/augmarketing/onePager2Article/3/_update" -H 'Content-Type: application/json' -d'
{
  "doc":{
    "title" : "build business build",
    "description" : "businessesded tes build businessesded",
    "contentForSearch" : "build business build-businessesded tes build businessesded--xxxxxxxxxxxxx"
  }
}'

curl -XGET "http://localhost:9200/augmarketing/onePager2Article/3"

curl -XPUT "http://localhost:9200/augmarketing/onePager2Article/3?pretty&pretty" -H 'Content-Type: application/json' -d'
{
    "id" : "3",
    "title" : "build business build",
    "description" : "businessesded tes build ",
    "path" : "/59631f4df0e72f2454000097/59631f3df0e72f2454000095/59635d45f0e72f3c62000075",
    "entry" : "article.html",
    "contentForSearch" : "build business build-businessesded tes build --xxxxxxxxxxxxx",
    "contentForEdit" : [ 
        {
            "blockName" : "文本块",
            "blockType" : "content-block",
            "isEdit" : false,
            "content" : `"<h1>xxxxxxxxxxxxx</h1>"`
        }
    ],
    "previewImgPath" : null,
    "mobilePreviewImgPath" : null,
    "resourcesPath" : null,
    "resources" : null,
    "onePagerId" : "59631f4df0e72f2454000097",
    "journalDate" : 20170706,
    "categoryId" : "59631f3df0e72f2454000095",
    "categoryName" : "cat_001aaa",
    "tags" : [ 
        "596337dee2cda7ba4c8b45a8", 
        "59633be0e2cda7b0778b4584"
    ],
    "status" : "SUBMITTED",
    "isEditFlag" : 0,
    "isDeleted" : 0,
    "submitId" : "59635d45f0e72f3c62000075",
    "createdAt" : "2017-07-10T10:56:05.000Z",
    "createdBy" : "18@qq.com",
    "lastUpdatedAt" : "2017-07-10T11:10:26.000Z",
    "lastUpdatedBy" : "18@qq.com"
}'





curl -XPUT "http://localhost:9200/augmarketing/test/_mapping" -H 'Content-Type: application/json' -d'
{
  "properties": {
    "id": {
      "type": "text" 
    },
    "description": {
      "type": "text" 
    },
    "journalDate": {
      "type": "long" 
    },
    "contentForSearch": {
      "type": "text" 
    },
    "lastUpdatedAt": {
      "type": "date" 
    }
  }
}'
curl -XGET "http://localhost:9200/augmarketing/test/_mapping"





































# 检查cluster健康状态（green, yellow, red）
GET /_cluster/health

# 获得集群上的nodes列表 
GET /_cat/nodes

# 列出所有的index
GET /_cat/indices?v&pretty

# 新建索引
PUT /customer?pretty&pretty

GET /_nodes/process\?pretty

# 插入数据
PUT /customer/external/1?pretty&pretty
{
  "name": "Abel Li"
}

# 查询数据
GET /customer/external/1?pretty&pretty

# 删除索引
DELETE /customer?pretty&pretty



# 检查文档是否存在
HEAD /augmarketing/onePager2Article/1

GET /website/blog/124

# 更新整个文档(覆盖原来的)
PUT /website/blog/123
{
  "title": "My first blog entry",
  "text":  "I am starting to get the hang of this...",
  "date":  "2014/01/02"
}


PUT /website/blog/127/_create
{
  "name": "Abel18"
}


PUT /megacorp/employee/1?pretty
{
    "first_name" : "John",
    "last_name" :  "Smith",
    "age" :        25,
    "about" :      "I love to go rock climbing",
    "interests": [ "sports", "music" ]
}
PUT /megacorp/employee/2?pretty
{
    "first_name" :  "Jane",
    "last_name" :   "Smith",
    "age" :         32,
    "about" :       "I like to collect rock albums",
    "interests":  [ "music" ]
}
PUT /megacorp/employee/3?pretty
{
    "first_name" :  "Douglas",
    "last_name" :   "Fir",
    "age" :         35,
    "about":        "I like to build cabinets",
    "interests":  [ "forestry" ]
}




# 查询 

# 在所有的索引中搜索所有的类型
GET /_search
# 在 website 索引中搜索所有的类型
GET /website/_search

# 查询在 blog 类型中 name 字段为  Abel 的所有文档：
GET /_all/blog/_search?q=name:Abel&pretty
# 包含 Abel 的所有文档
GET /_search?q=Abel&pretty
# 使用查询表达式搜索
GET /megacorp/employee/_search?pretty
{
    "query" : {
        "match" : {
            "last_name" : "Smith"
        }
    }
}
# range 过滤器(where)
GET /megacorp/employee/_search?pretty
{
    "query" : {
        "bool": {
            "must": {
                "match" : {
                    "last_name" : "smith" 
                }
            },
            "filter": {
                "range" : {
                    "age" : { "gt" : 30 } 
                }
            }
        }
    }
}
# 模糊查询"rock climbing"匹配rock 和 climbing， 结果默认按照相关性得分排序  
GET /megacorp/employee/_search?pretty
{
    "query" : {
        "match" : {
            "about" : "rock climbing"
        }
    }
}
# 精确搜索"rock climbing"
GET /megacorp/employee/_search?pretty
{
    "query" : {
        "match_phrase" : {
            "about" : "rock climbing"
        }
    }
}
# 分析 & 聚合
GET /megacorp/employee/_search
{
    "aggs" : {
        "all_interests" : {
            "terms" : { "field" : "interests" },
            "aggs" : {
                "avg_age" : {
                    "avg" : { "field" : "age" }
                }
            }
        }
    }
}

# 分页 size 显示应该返回的结果数量，默认是 10
#      from 显示应该跳过的初始结果数量，默认是 0
GET /_search?size=5&pretty
GET /_search?size=5&from=5&pretty
GET /_search?size=5&from=15&pretty







# 列出所有的index
GET /_cat/indices?v&pretty

# 新建索引
PUT /augmarketing?pretty&pretty

# 插入数据
PUT /augmarketing/onePager2Article/59635d45f0e72f3c62000077?pretty&pretty
{
    "id" : "59635d45f0e72f3c62000077",
    "title" : "t",
    "description" : "t",
    "path" : "/59631f4df0e72f2454000097/59631f3df0e72f2454000095/59635d45f0e72f3c62000075",
    "entry" : "article.html",
    "contentForSearch" : "t-t--xxxxxxxxxxxxx-",
    "contentForEdit" : [ 
        {
            "blockName" : "文本块",
            "blockType" : "content-block",
            "isEdit" : false,
            "content" : `"<h1>xxxxxxxxxxxxx</h1>"`
        }
    ],
    "previewImgPath" : null,
    "mobilePreviewImgPath" : null,
    "resourcesPath" : null,
    "resources" : null,
    "onePagerId" : "59631f4df0e72f2454000097",
    "journalDate" : 20170713,
    "categoryId" : "59631f3df0e72f2454000095",
    "categoryName" : "cat_001aaa",
    "tags" : [ 
        "596337dee2cda7ba4c8b45a8", 
        "59633be0e2cda7b0778b4584"
    ],
    "status" : "SUBMITTED",
    "isEditFlag" : 0,
    "isDeleted" : 0,
    "submitId" : "59635d45f0e72f3c62000075",
    "createdAt" : "2017-07-10T10:56:05.000Z",
    "createdBy" : "18@qq.com",
    "lastUpdatedAt" : "2017-07-10T11:10:26.000Z",
    "lastUpdatedBy" : "18@qq.com"
}

# 查看字段类型
GET /augmarketing/onePager2Article/_mapping

GET /augmarketing/onePager2Article/_search

GET /augmarketing/onePager2Article/_search?q=title:t&pretty

GET /augmarketing/onePager2Article/_search?pretty
{
  "query" : {
      "match" : {
          "tags": "59635d45f0e72f3c62000077"
      }
  }
}

# 多条件查询 & 嵌套查询 
GET /augmarketing/onePager2Article/_search?pretty
{
  "query": {
    "bool": {
      "must":     [
                  { "match": { "title": "t" }},
                  { "match": { "contentForEdit.blockType": "content-block"}}
      ],
      "must_not": { "match": { "title": "lazy"  }},
      "should": [
                  { "match": { "contentForSearch": "t-t--xxxxxxxxxxxxx-" }},
                  { "match": { "title": "t"   }}
      ]
    }
  }
}

# 排序 
GET /augmarketing/onePager2Article/_search?pretty
{
    "sort": { "journalDate": { "order": "asc" }}
}

# 创建表，自定义类型 
PUT /augmarketing/onePager2Journal/_mapping
{
  "properties": {
    "id": {
      "type": "text" 
    },
    "title": {
      "type": "text" 
    },
    "journalDate": {
      "type": "long" 
    },
    "createdBy": {
      "type": "text" 
    },
    "createdAt": {
      "type": "date" 
    },
    "testBoolean": {
      "type": "boolean" 
    }
  }
}

GET /augmarketing/onePager2Journal/_mapping



GET /augmarketing/onePager2Article/_search

GET /augmarketing/onePager2Article/_search?pretty
{
  "query" : {
      "match" : {
          "contentForSearch": "businessesded"
      }
  },
    "highlight": {
        "pre_tags" : ["<span class='style'>"],
        "post_tags" : ["</span>"],
        "fields" : {
            "contentForSearch" : {}
        }
  },
  "sort": { 
    "journalDate": { "order": "desc" },
    "_score": { "order": "desc" }
  }
}

# Update
POST /augmarketing/onePager2Article/3/_update
{
  "doc":{
    "title" : "build business build",
    "description" : "businessesded tes build businessesded",
    "contentForSearch" : "build business build-businessesded tes build businessesded--xxxxxxxxxxxxx"
  }
}

GET /augmarketing/onePager2Article/3

PUT /augmarketing/onePager2Article/3?pretty&pretty
{
    "id" : "3",
    "title" : "build business build",
    "description" : "businessesded tes build ",
    "path" : "/59631f4df0e72f2454000097/59631f3df0e72f2454000095/59635d45f0e72f3c62000075",
    "entry" : "article.html",
    "contentForSearch" : "build business build-businessesded tes build --xxxxxxxxxxxxx",
    "contentForEdit" : [ 
        {
            "blockName" : "文本块",
            "blockType" : "content-block",
            "isEdit" : false,
            "content" : `"<h1>xxxxxxxxxxxxx</h1>"`
        }
    ],
    "previewImgPath" : null,
    "mobilePreviewImgPath" : null,
    "resourcesPath" : null,
    "resources" : null,
    "onePagerId" : "59631f4df0e72f2454000097",
    "journalDate" : 20170706,
    "categoryId" : "59631f3df0e72f2454000095",
    "categoryName" : "cat_001aaa",
    "tags" : [ 
        "596337dee2cda7ba4c8b45a8", 
        "59633be0e2cda7b0778b4584"
    ],
    "status" : "SUBMITTED",
    "isEditFlag" : 0,
    "isDeleted" : 0,
    "submitId" : "59635d45f0e72f3c62000075",
    "createdAt" : "2017-07-10T10:56:05.000Z",
    "createdBy" : "18@qq.com",
    "lastUpdatedAt" : "2017-07-10T11:10:26.000Z",
    "lastUpdatedBy" : "18@qq.com"
}





PUT /augmarketing/test/_mapping
{
  "properties": {
    "id": {
      "type": "text" 
    },
    "description": {
      "type": "text" 
    },
    "journalDate": {
      "type": "long" 
    },
    "contentForSearch": {
      "type": "text" 
    },
    "lastUpdatedAt": {
      "type": "date" 
    }
  }
}
GET /augmarketing/test/_mapping




