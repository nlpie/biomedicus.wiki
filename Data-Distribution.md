# Packaging the data distribution
For example, from the data folder that you want to distribute execute the following command.

```bash
zip -r ../biomedicus-${VERSION}-standard-data.zip * --exclude="**/.DS_Store" --exclude="**/LOG"
```
