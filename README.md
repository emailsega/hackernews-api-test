# hackernews-api-test
This project contains automated API tests for the HackerNews Firebase API (v0).
It uses Python with `pytest` and `requests` to verify the functionality and
data integrity of various HackerNews endpoints.

## Project Structure

- `tests/test_hackernews_api.py`: Contains all the API test cases.
- `requirements.txt`: Lists the Python dependencies.
- `README.md`: This file.
- `.gitignore`: Standard Python gitignore.

## Prerequisites

- Python 3.8+
- `pip` (Python package installer)

## Setup Instructions

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/your_username/hackernews-api-test.git
    cd hackernews-api-test
    ```

    *(Note: You'll need to create this repository on GitHub first and push this code.)*

2.  **Create a virtual environment (recommended):**

    ```bash
    python3 -m venv venv
    source venv/bin/activate  # On Windows: `venv\Scripts\activate`
    ```

3.  **Install dependencies:**

    ```bash
    pip install -r requirements.txt
    ```

## How to Run Tests

1.  **Activate your virtual environment** (if you created one):
    ```bash
    source venv/bin/activate
    ```

2.  **Run pytest from the project root directory:**

    ```bash
    pytest
    ```

    To see more detailed output, including print statements:

    ```bash
    pytest -s -v
    ```

## API Endpoints Tested

- `https://hacker-news.firebaseio.com/v0/topstories.json`
- `https://hacker-news.firebaseio.com/v0/item/{item_id}.json`

## Test Cases Covered

The test suite covers the following scenarios:

1.  **Retrieving Top Stories:**
    *   Verifies that the `topstories.json` endpoint returns a 200 OK status.
    *   Ensures the response is a non-empty list of integers (item IDs).

2.  **Retrieving a Specific Top Story (Item):**
    *   Fetches the list of top story IDs.
    *   Retrieves the details of the very first top story using its ID.
    *   Validates the item's structure, type (`story`), and presence of key fields like `id`, `by`, `time`, `title`.

3.  **Retrieving the First Comment of a Top Story:**
    *   Fetches top story IDs and iterates to find a story that *has* comments.
    *   Retrieves the story details.
    *   If comments exist, it fetches the details of the first comment (`kid`).
    *   Validates the comment's structure, type (`comment`), presence of `text`, `by`, and `parent` ID matching the story's ID.

4.  **Edge Cases:**
    *   **Non-existent Item ID:** Tests that requesting a very large, non-existent item ID returns `null` with a 200 OK status (HackerNews API behavior).
    *   **Invalid Item ID Format:** Tests that requesting an item with a non-numeric ID also returns `null` with a 200 OK status.
