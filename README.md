# Wedding seating

A page guests open on their phone. They type a name or tap a table on the Sảnh Iris floor plan and see the seat, the tablemates, and the walk from the entrance past the vow stage.

## For guests

Open the site, type your name, and tap the result. You can also tap a table on the map. Green tables already have names. A gold ring is the table you picked.

## Update the seating

Guest names live in `index.html`, in `INITIAL_GUEST_DATA`. The spreadsheet copy is `Sanh_Daisy_Wedding_Seating_Chart (2).csv`.

On the page, the footer has **Coordinator / Staff Mode**. Uploading a CSV there updates the list on that phone only. Columns: `Table Number, Table Group, Seat Number, Guest Name, VIP Status, Dietary / Extra Info`. VIP status can be `VIP` or `yes`.

## Put it on GitHub Pages

1. Push this folder to the `main` branch of a public repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. The site will be at `https://YOUR-NAME.github.io/REPOSITORY-NAME/`.

The Halloween party uses the same steps and is at https://partyteamlat.github.io/halloween/.

This seating page is at https://partyteamlat.github.io/wedding/.
