Welcome to the DTS-Web-Developer wiki!

push data repo dari local ke github.

**perbedaan git pull dengan git fetch**

* Perintah git pull akan mengambil commit terbaru lalu otomatis menggabungkan (merge) dengan branch yang aktif.
* Sedangkan git fetch akan mengambil commit saja. Perintah git fetch tidak akan langsung melakukan merge.

`git fetch origin master`

Then follow these steps to merge:


`git pull origin master`

`git add .`

`git commit -m 'pesan commit' `

`git push origin master`

==============================================



Menghapus directory atau file melalui git bash

`git rm -r --cached myFolder`

`git commit -m 'Remove the now ignored directory myFolder' `

`git push origin master`
