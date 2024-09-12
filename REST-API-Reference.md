# Crawling Component Rest API Call Reference

**Table of Contents:**

1. [List of Endpoints](#list-of-endpoints)
2. [Data Message Examples](#data-message-examples)

## List of Endpoints

The `{url}` variable is the IP where the service is hosted. In the examples below, it will be `localhost`.

### 1. From the Internal REST API

| #   | Request Method | Endpoint                                                    | Description                                             | Crawl Type  |
| :-: | -------------: | ----------------------------------------------------------- | ------------------------------------------------------- | :---------- |
| 1   | GET            | {url}:5000/crawlers                                         | Retrieve all crawlers                                   | **1, 2, 3** |
| 2   | GET            | {url}:5000/crawlers/{crawler_id}                            | Retrieve specific crawler                               | **1, 2, 3** |
| 3   | POST           | {url}:5000/crawlers/{crawler_id}                            | Create a new crawler                                    | **1, 2, 3** |
| 4   | POST           | {url}:5000/crawlers/{crawler_id}/link_filters_file          | Add file with link filters                              | **2, 3**    |
| 5   | GET            | {url}:5000/crawlers/{crawler_id}/seedFinder                 | Retrieve SeedFinder query                               | **1**       |
| 6   | POST           | {url}:5000/crawlers/{crawler_id}/seedFinder                 | Add SeedFinder query                                    | **1**       |
| 7   | GET            | {url}:5000/crawlers/{crawler_id}/seeds                      | Retrieve all seed URLs                                  | **1, 2, 3** |
| 8   | POST           | {url}:5000/crawlers/{crawler_id}/seeds/add_file             | Add file of seed URLs                                   | **1, 2, 3** |
| 9   | POST           | {url}:5000/crawlers/{crawler_id}/seeds/add_single           | Add individual seed URL                                 | **1, 2, 3** |
| 10  | DELETE         | {url}:5000/crawlers/{crawler_id}/seeds/remove_single        | Remove specific seed URL                                | **1, 2, 3** |
| 11  | GET            | {url}:5000/crawlers/{crawler_id}/training_urls              | Retrieve the training URLs                              | **1**       |
| 12  | POST           | {url}:5000/crawlers/{crawler_id}/training_url/add_single    | Add individual training URL                             | **1**       |
| 13  | POST           | {url}:5000/crawlers/{crawler_id}/training_url/add_file      | Add file of training URLs                               | **1**       |
| 14  | DELETE         | {url}:5000/crawlers/{crawler_id}/training_url/remove_single | Remove specific training URL                            | **1**       |
| 15  | GET            | {url}:5000/crawlers/{crawler_id}/crawled_pages              | Retrieve crawled pages                                  | **1, 2, 3** |
| 16  | POST           | {url}:5000/crawlers/{crawler_id}/cookie                     | Add Session Cookies to access pages with authentication | **2, 3**    |
| 17  | GET            | {url}:5000/crawlers/{crawler_id}/start_crawl                | Start a crawl                                           | **1, 2, 3** |
| 18  | GET            | {url}:5000/crawlers/{crawler_id}/stop_crawl                 | Stop a crawl                                            | **1, 2, 3** |
| 19  | GET            | {url}:5000/ports                                            | Retrieve available/occupied ports                       | **1, 2, 3** |
| 20  | GET            | {url}:5000/content_ranking/config                           | Retrieve configuration of Content Ranking               | -           |
| 21  | PUT            | {url}:5000/content_ranking/config                           | Update configuration of Content Ranking                 | -           |
| 22  | POST           | {url}:5000/content_ranking/config                           | Add configuration of Content Ranking                    | -           |
| 23  | GET            | {url}:5000/content_ranking/classifier                       | Retrieve the type of classifier for Content Ranking     | -           |
| 24  | PUT            | {url}:5000/content_ranking/classifier                       | Update the type of classifier for Content Ranking       | -           |
| 25  | GET            | {url}:5000/content_ranking/start                            | Start Content Ranking                                   | -           |
| 26  | GET            | {url}:5000/content_ranking/stop                             | Stop Content Ranking                                    | -           |
| 27  | GET            | {url}:5000/ner/start                                        | Start Named Entity Recognition                          | -           |
| 28  | GET            | {url}:5000/ner/stop                                         | Stop Named Entity Recognition                           | -           |

#### Crawl Types

| Crawl Type Name      | Crawl Type No |
| :------------------- | :------------ |
| Focused Crawl        | **1**         |
| In-Depth Crawl Clear | **2**         |
| In-Depth Crawl Dark  | **3**         |

### 2. From the ACHE REST API

In the `{port}` variable, the port number specified when creating a crawler (**Endpoint 1.3**) is expected.

| #   | Request Method | Endpoint                            | Description                       |
| :-: | -------------: | ----------------------------------- | --------------------------------- |
| 1   | GET            | {url}:{port}/crawls/default/status  | Retrieve the status of a crawler  |
| 2   | GET            | {url}:{port}/crawls/default/metrics | Retrieve the metrics of a crawler |

## Data Message Examples

### 1.1 - Retrieve all crawlers

**GET:** `http://{url}:5000/crawlers`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/crawlers'
```

---

### 1.2 - Retrieve specific crawler

**GET:** `http://{url}:5000/crawlers/{crawler_id}`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/crawlers/foc_01'
```

**Parameters:**

| Field        | Description                | Type   | Value Restrictions | In   | Required |
| -----------: | -------------------------- | ------ | ------------------ | ---- | :------: |
| `crawler_id` | ID of crawler to retrieve  | String | None               | path | Yes      |

---

### 1.3  - Create a new crawler

**POST:** `http://{url}:5000/crawlers/{crawler_id}`

```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
    "crawler_type": "focused",
    "port": 8083
}' http://localhost:5000/api/crawlers/foc_01'
```

**Parameters:**

| Field         | Description                   | Type    | Value Restrictions                     | In   | Required |
| ------------: | ----------------------------- | ------- | -------------------------------------- | ---- | :------: |
| `crawler_id`  | The ID of crawler to retrieve | String  | None                                   | path | Yes      |
| `crawler_type`| The type of the crawler       | String  | [focused, indepth_clear, indepth_dark] | body | Yes      |
| `port`        | The port of the crawler       | Integer | None                                   | body | Yes      |

---

### 1.4 - Add file with link filters

**POST:** `http://{url}:5000/crawlers/{crawler_id}/link_filters_file`

```bash
curl -X POST --header 'Content-Type: multipart/form-data' --header 'Accept: text/html' {"type":"formData"} http://localhost:5000/api/crawlers/ind_01/link_filters_file'
```

**Parameters:**

| Field               | Description                     | Type   | Value Restrictions | In       | Required |
| ------------------: | ------------------------------- | ------ | ------------------ | -------- | :------: |
| `crawler_id`        | The ID of crawler to retrieve   | String | None               | path     | Yes      |
| `link_filters_file` | The link filters file to upload | File   | None               | formData | Yes      |

---

### 1.5 - Retrieve SeedFinder query

**GET:** `http://{url}:5000/crawlers/{crawler_id}/seedFinder`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/crawlers/foc_01/seedFinder'

```

**Parameters:**

| Field              | Description                       | Type   | Value Restrictions | In   | Required |
| -----------------: | --------------------------------- | ------ | ------------------ | ---- | :------: |
| `crawler_id`       | The ID of crawler to retrieve     | String | None               | path | Yes      |

---

### 1.6 - Add SeedFinder query

**POST:** `http://{url}:5000/crawlers/{crawler_id}/seedFinder`

```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
    "seedFinder_query": "iot vulnerabilities"
}' http://localhost:5000/api/crawlers/foc_01/seedFinder'
```

**Parameters:**

| Field              | Description                       | Type   | Value Restrictions | In   | Required |
| -----------------: | --------------------------------- | ------ | ------------------ | ---- | :------: |
| `crawler_id`       | The ID of crawler to retrieve     | String | None               | path | Yes      |
| `seedFinder_query` | The query for the SeedFinder tool | String | None               | body | Yes      |

---

### 1.7 - Retrieve all seed URLs

**GET:** `http://{url}:5000/crawlers/{crawler_id}/seeds`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/crawlers/foc_01/seeds'
```

**Parameters:**

| Field              | Description                       | Type   | Value Restrictions | In   | Required |
| -----------------: | --------------------------------- | ------ | ------------------ | ---- | :------: |
| `crawler_id`       | The ID of crawler to retrieve     | String | None               | path | Yes      |

---

### 1.8 - Add file of seed URLs

**POST:** `http://{url}:5000/crawlers/{crawler_id}/seeds/add_file`

```bash
curl -X POST --header 'Content-Type: multipart/form-data' --header 'Accept: text/html' {"type":"formData"} http://localhost:5000/api/crawlers/foc_01/seeds/add_file'
```

**Parameters:**

| Field               | Description                     | Type   | Value Restrictions | In       | Required |
| ------------------: | ------------------------------- | ------ | ------------------ | -------- | :------: |
| `crawler_id`        | The ID of crawler to retrieve   | String | None               | path     | Yes      |
| `seed_file`         | The seed file to upload         | File   | None               | formData | Yes      |

---

### 1.9 - Add individual seed URL

**POST:** `http://{url}:5000/crawlers/{crawler_id}/seeds/add_single`

```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
    "seed_url": "www.example1.com"
}' http://localhost:5000/api/crawlers/foc_01/seeds/add_single'
```

**Parameters:**

| Field        | Description                   | Type   | Value Restrictions  | In   | Required |
| -----------: | ----------------------------- | ------ | ------------------- | ---- | :------: |
| `crawler_id` | The ID of crawler to retrieve | String | None                | path | Yes      |
| `seed_url`   | The seed url to add           | String | None                | body | Yes      |

---

### 1.10 - Remove specific seed URL

**DELETE:** `http://{url}:5000/crawlers/{crawler_id}/seeds/remove_single`

```bash
curl -X DELETE --header 'Accept: text/html' http://localhost:5000/api/crawlers/foc_01/seeds/remove_single?offset=1'
```

**Parameters:**

| Field        | Description                                | Type    | Value Restrictions  | In    | Required |
| -----------: | ------------------------------------------ | ------- | ------------------- | ----- | :------: |
| `crawler_id` | The ID of crawler to retrieve              | String  | None                | path  | Yes      |
| `offset`     | Position of the seed URL to be removed     | Integer | None                | query | Yes      |

---

### 1.11 - Retrieve the training URLs

**GET:** `http://{url}:5000/crawlers/{crawler_id}/training_urls`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/crawlers/foc_01/training_urls?url_type=positive'
```

**Parameters:**

| Field           | Description                   | Type   | Value Restrictions   | In       | Required |
| --------------: | ----------------------------- | ------ | -------------------- | -------- | :------: |
| `crawler_id`    | The ID of crawler to retrieve | String | None                 | path     | Yes      |
| `url_type`      | The type of training URL      | String | [positive, negative] | query    | Yes      |

---

### 1.12 - Add individual training URL

**POST:** `http://{url}:5000/crawlers/{crawler_id}/training_url/add_single`

```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
    "training_url": "positive_example.com"
}' http://localhost:5000/api/crawlers/foc_01/training_urls/add_single?url_type=positive'
```

**Parameters:**

| Field           | Description                   | Type   | Value Restrictions   | In       | Required |
| --------------: | ----------------------------- | ------ | -------------------- | -------- | :------: |
| `crawler_id`    | The ID of crawler to retrieve | String | None                 | path     | Yes      |
| `training_url`  | The training url to add       | String | None                 | body     | Yes      |
| `url_type`      | The type of training URL      | String | [positive, negative] | query    | Yes      |

---

### 1.13 - Add file of training URLs

**POST:** `http://{url}:5000/crawlers/{crawler_id}/training_url/add_file`

```bash
curl -X POST --header 'Content-Type: multipart/form-data' --header 'Accept: text/html' {"type":"formData"} http://localhost:5000/api/crawlersfoc_01/training_urls/add_file?url_type=positive'
```

**Parameters:**

| Field           | Description                   | Type   | Value Restrictions   | In       | Required |
| --------------: | ----------------------------- | ------ | -------------------- | -------- | :------: |
| `crawler_id`    | The ID of crawler to retrieve | String | None                 | path     | Yes      |
| `training_file` | The training file to upload   | File   | None                 | formData | Yes      |
| `url_type`      | The type of training URL      | String | [positive, negative] | query    | Yes      |

---

### 1.14 - Remove specific training URL

**DELETE:** `http://{url}:5000/crawlers/{crawler_id}/training_url/remove_single`

```bash
curl -X DELETE --header 'Accept: text/html' http://localhost:5000/api/crawlers/foc_01/training_urls/remove_single?offset=1&url_type=positive'
```

**Parameters:**

| Field           | Description                                    | Type    | Value Restrictions   | In       | Required |
| --------------: | ---------------------------------------------- | ------- | -------------------- | -------- | :------: |
| `crawler_id`    | The ID of crawler to retrieve                  | String  | None                 | path     | Yes      |
| `offset`        | Position of the training URL to be removed     | Integer | None                 | query    | Yes      |
| `url_type`      | The type of training URL                       | String  | [positive, negative] | query    | Yes      |

---

### 1.15 - Retrieve crawled pages

**GET:** `http://{url}:5000/crawlers/{crawler_id}/crawled_pages`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/crawlers/foc_01/crawled_pages?page_type=relevant'
```

**Parameters:**

| Field           | Description                   | Type   | Value Restrictions      | In       | Required |
| --------------: | ----------------------------- | ------ | ----------------------- | -------- | :------: |
| `crawler_id`    | The ID of crawler to retrieve | String | None                    | path     | Yes      |
| `page_type`     | The type of crawled pages     | String | [relevant, nonrelevant] | query    | Yes      |

---

### 1.16 - Add Session Cookies to access pages with authentication

**POST:** `http://{url}:5000/crawlers/{crawler_id}/cookie`

```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
    "cookies": "cookie1",
    "domain": "website1.com",
    "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
}' http://localhost:5000/api/crawlers/ind_01/cookie'
```

**Parameters:**

| Field         | Description                    | Type   | Value Restrictions | In   | Required |
| ------------: | ------------------------------ | ------ | ------------------ | ---- | :------: |
| `crawler_id`  | The ID of crawler to retrieve  | String | None               | path | Yes      |
| `domain`      | The domain of the cookie       | String | None               | body | Yes      |
| `cookie`      | The session cookie to be added | String | None               | body | Yes      |
| `user_agent`  | The user-agent of the browser  | String | None               | body | Yes      |

---

### 1.17 - Start a crawl

**GET:** `http://{url}:5000/{crawler_id}/start_crawl`

```bash
curl -X GET --header 'Accept: text/html' http://localhost:5000/api/crawlers/foc_01/start_crawl'
```

**Parameters:**

| Field           | Description                | Type   | Value Restrictions | In       | Required |
| --------------: | -------------------------- | ------ | ------------------ | -------- | :------: |
| `crawler_id`    | The ID of crawler to start | String | None               | path     | Yes      |

---

### 1.18 - Stop a crawl

**GET:** `http://{url}:5000/{crawler_id}/stop_crawl`

```bash
curl -X GET --header 'Accept: text/html' http://localhost:5000/api/crawlers/foc_01/stop_crawl'
```

**Parameters:**

| Field           | Description               | Type   | Value Restrictions | In       | Required |
| --------------: | ------------------------- | ------ | ------------------ | -------- | :------: |
| `crawler_id`    | The ID of crawler to stop | String | None               | path     | Yes      |

---

### 1.19 - Retrieve available/occupied ports

**GET:** `http://{url}:5000/ports`

```bash
curl -X GET --header 'Accept: text/html' http://localhost:5000/api/ports?available=True'
```

**Parameters:**

| Field           | Description                          | Type    | Value Restrictions | In       | Required |
| --------------: | ------------------------------------ | ------- | ------------------ | -------- | :------: |
| `available`     | The availability status of the ports | Boolean | [True, False]      | query    | Yes      |

---

### 1.20 - Read configuration for Content Ranking

**GET:** `http://{url}:5000/content_ranking/config`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/content_ranking/config'
```

---

### 1.21 - Update configuration of Content Ranking

**PUT:** `http://{url}:5000/content_ranking/config`

```bash
curl -X PUT --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
   "classifier_type": "word2vec",
   "dimensions": 250,
   "min_count": 1,
   "top_n": 15,
   "window": 10
 }' http://localhost:5000/api/content_ranking/config'
```

**Parameters:**

| Field                     | Description                                                               | Type    | Value Restrictions      | In       | Required |
| ------------------------: | ------------------------------------------------------------------------- | ------- | ----------------------- | -------- | :------: |
| `dimensions`              | The number of dimensions of the word2vec model                            | Integer | None                    | Body     |  No     |
| `window`                  | Maximum distance between the current and predicted word within a sentence | Integer | None                    | Body     |  No     |
| `min_count`               | Minimum number of word occurrences to be accounted by the word2vec model  | Integer | None                    | Body     |  No     |
| `top_n`                   | Number of top words to compare with Tags                                  | Integer | None                    | Body     |  No     |
| `classifier_type`         | The available classifiers for Content Ranking                             | String  | [word2vec]              | Body     |  Yes     |

---

### 1.22 - Add configuration of Content Ranking

**POST:** `http://{url}:5000/content_ranking/config`

```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
    "dimensions": 150,
    "min_count": 1,
    "top_n": 10,
    "window": 5,
    "classifier_type": "word2vec"
}' http://localhost:5000/api/content_ranking/config'
```

**Parameters:**

| Field                     | Description                                                               | Type    | Value Restrictions      | In       | Required |
| ------------------------: | ------------------------------------------------------------------------- | ------- | ----------------------- | -------- | :------: |
| `dimensions`              | The number of dimensions of the word2vec model                            | Integer | None                    | Body     |  No     |
| `window`                  | Maximum distance between the current and predicted word within a sentence | Integer | None                    | Body     |  No     |
| `min_count`               | Minimum number of word occurrences to be accounted by the word2vec model  | Integer | None                    | Body     |  No     |
| `top_n`                   | Number of top words to compare with Tags                                  | Integer | None                    | Body     |  No     |
| `classifier_type`         | The available classifiers for Content Ranking                             | String  | [word2vec]              | Body     |  Yes     |

---

### 1.23 - Retrieve the type of classifier for Content Ranking

**GET:** `http://{url}:5000/content_ranking/classifier`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/content_ranking/classifier'
```

---

### 1.24 - Update the type of classifier for Content Ranking

**PUT:** `http://{url}:5000/content_ranking/sclassifier`

```bash
curl -X PUT --header 'Content-Type: application/json' --header 'Accept: text/html' -d '{
    "classifier_type": "word2vec"
}' http://localhost:5000/api/content_ranking/classifier'


curl -X PUT --header 'Content-Type: application/json' --header 'Accept: text/html' http://localhost:5000/api/content_ranking/classifier?classifier_type=word2vec'


```

**Parameters:**

| Field             | Description                                   | Type   | Value Restrictions | In       | Required |
| ----------------: | --------------------------------------------- | ------ | ------------------ | -------- | :------: |
| `classifier_type` | The available classifiers for Content Ranking | String | [word2vec]         | query    | Yes      |

---

### 1.25 - Start Content Ranking

**GET:** `http://{url}:5000/content_ranking/start`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/content_ranking/start'
```

---

### 1.26 - Stop Content Ranking

**GET:** `http://{url}:5000/content_ranking/stop`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/content_ranking/stop'
```

---

### 1.27 - Start Named Entity Recognition

**GET:** `http://{url}:5000/ner/start`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/ner/start'
```

---

### 1.28 - Stop Named Entity Recognition

**GET:** `http://{url}:5000/ner/stop`

```bash
curl -X GET --header 'Accept: application/json' http://localhost:5000/api/ner/stop'
```

---

### 2.1 - Retrieve the status of a crawler

**GET:** `http://{url}:{port}/crawls/default/status`

```bash
curl -X GET --header 'Accept: application/json' 'http://localhost:8083/crawls/default/status'
```

**Parameters:**

| Field  | Description             | Type    | Value Restrictions | In   | Required |
| -----: | ----------------------- | ------- | ------------------ | ---- | :------: |
| `port` | The port of the crawler | Integer | None               | path | Yes      |

---

### 2.2 - Retrieve the metrics of a crawler

**GET:** `http://{url}:{port}/crawls/default/metrics`

```bash
curl -X GET --header 'Accept: application/json' 'http://localhost:8083/crawls/default/metrics'
```

**Parameters:**

| Field  | Description             | Type    | Value Restrictions | In   | Required |
| -----: | ----------------------- | ------- | ------------------ | ---- | :------: |
| `port` | The port of the crawler | Integer | None               | path | Yes      |
