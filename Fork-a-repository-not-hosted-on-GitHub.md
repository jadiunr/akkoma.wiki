```
git clone https://akkoma.dev/AkkomaGang/akkoma.git
cd akkoma
git remote set-url origin git@github.com:jadiunr/akkoma.git
git remote add upstream https://akkoma.dev/AkkomaGang/akkoma.git
# ensure
git remote -v

git push
# if you want upstream tags
git fetch upstream
git push --tags
```