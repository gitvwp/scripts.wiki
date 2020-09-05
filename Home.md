#Download input.txt
youtube-dl --write-sub --sub-lang en --restrict-filenames -f best -ciw -v -o "individual/%%(title)s-%%(upload_date)s-%%(id)s.%%(ext)s" --batch-file=input.txt