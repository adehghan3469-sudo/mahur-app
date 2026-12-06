# mahur-app
unzip mahur_next_complete.zip
shopt -s dotglob
mv landing_extract/* .
rmdir landing_extract
git add .
git commit -m "Extract Mahur Next.js app"
git push
