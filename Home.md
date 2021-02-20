Welcome to the RonBun wiki!

0.. 準備。
```
git clone https://github.com/kygkygkyg/RonBun
git remote add upstream https://github.com/kazuki-iwanaga/RonBun
```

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
git checkout yuga
git merge main
git push origin yuga
```
4. GitHub上でプルリクエストを投げる。