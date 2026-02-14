## PRD – Search Engine V1 (Basic Indexing)

### 1. Summary

Build a **basic web search engine** that can crawl web pages, build an index, and allow users to search for pages containing specific keywords.

### 2. Goals

- **Crawl** web pages and extract text content.
- **Index** pages by keywords.
- Allow users to **search** for pages containing keywords.

### 3. Non-goals

- No ranking algorithms (results in any order).
- No relevance scoring.
- No advanced features like phrase search, boolean operators.
- No real-time indexing (batch processing is fine).

### 4. Users & Use Cases

- **End Users**
  - Search for web pages by keywords.
  - View search results with page titles and URLs.

- **System Administrators**
  - Manage crawl schedule.
  - Monitor indexing progress.

### 5. Functional Requirements

- **Web Crawling**
  - Crawl web pages:
    - start from seed URLs,
    - follow links to discover new pages,
    - extract text content from HTML.
  - Respect robots.txt and rate limits.

- **Indexing**
  - Build an inverted index:
    - map keywords to pages containing them,
    - store page metadata (URL, title, snippet).
  - Index pages in batches.

- **Search**
  - Users can search by keywords:
    - input: search query (one or more keywords),
    - output: list of pages containing keywords.
  - Return page title, URL, and snippet.

- **Basic Result Display**
  - Show search results:
    - page title,
    - URL,
    - text snippet (excerpt from page).

### 6. Non-functional Requirements & Constraints

- **Scale (V1)**
  - Suitable for indexing thousands to hundreds of thousands of pages.
  - Handle moderate search traffic.

- **Performance**
  - Search should return results quickly (< 1 second).
  - Crawling can be slower (background process).

- **Storage**
  - Efficiently store index data.
  - Handle storage for crawled page content.

### 7. Success Metrics

- Pages are successfully crawled and indexed.
- Search returns relevant pages (containing keywords).
- Search completes quickly.

### 8. Open Questions (for you to decide)

- How do you structure the inverted index (data structure)?
- How do you handle duplicate pages or URLs?
- What is your crawl strategy (breadth-first, depth-first)?
