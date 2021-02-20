Welcome to the RonBun wiki!

1. `main(local)`を最新の`upstream/main`に更新する。
```
git fetch upstream
git checkout main
git merge upstream/main
```
2. 最新の`upstream/main`をマージした`main(local)`から作業ブランチを切る。
```
git branch yuga
git checkout yuga
# edit something
git add hogehoge
git commit -m "Modified hogehoge"
```
3. コンフリクトを解決してから`push`する。
```
git checkout main
git fetch upstream
git merge upstream/main
git merge yuga
git push origin main
```
4. GitHub上でプルリクエストを投げる。
5. プルリクエストがマージされたら作業ブランチを畳む。
```
git branch -d yuga
```