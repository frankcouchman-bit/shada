Use the **playwright mcp** to run this smoke test:

1. Navigate to `http://localhost:3000`.
2. Click **Try Demo** or go to `/article-writer`.
3. Type `Best AI writer for agencies` into the topic input.
4. Click **Generate**.
5. Read me:
   - Any console errors or failed network requests.
   - The generated title and the first two H2 headings.
6. Verify there is at least one internal link back to `/`.
