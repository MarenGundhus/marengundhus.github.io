
---
## Bilder på hjemskjerm

<!--<div class="homephotos">
    <img class="polaroid" src="assets/images/tre_1.jpg" alt="tre" style="width:500px;">
    <img class="polaroid" src="assets/images/tre_2.jpg" alt="tre" style="width:500px;">
    <img class="polaroid" src="assets/images/skilt.jpg" alt="skilt" style="width:500px;">
    <img class="polaroid" src="assets/images/knivtid.jpg" alt="kar poserer med kniv" style="width:500px;">
    <img class="polaroid" src="assets/images/ramen_1.jpg" alt="ramen" style="width:500px;">
    <img class="polaroid" src="assets/images/ramen_2.jpg" alt="ramen" style="width:500px;">
    <img class="polaroid" src="assets/images/golden_hour.jpg" alt="solnedgang" style="width:500px;">
    <img class="polaroid" src="assets/images/frokost.jpg" alt="frokostbord" style="width:500px;">
    <img class="polaroid" src="assets/images/blader_2.jpg" alt="blader" style="width:500px;">
    <img class="polaroid" src="assets/images/park.jpg" alt="nygårdsparken" style="width:500px;">
    <img class="polaroid" src="assets/images/konsert.jpg" alt="konsert" style="width:500px;">
    <img class="polaroid" src="assets/images/vinter_1.jpg" alt="vintertur" style="width:500px;">
    <img class="polaroid" src="assets/images/snøkatt.jpg" alt="vintertur" style="width:500px;">
    <img class="polaroid" src="assets/images/snegler.jpg" alt="kanelsegler" style="width:500px;">
     <img class="polaroid" src="assets/images/peis.jpg" alt="peis" style="width:500px;">
</div>-->

## style for bilder på hjemskjerm
.homephotos {
    display: flex;
    justify-content: space-around;
    overflow-x: scroll;
}
img.polaroid {
    background-color: whitesmoke;
    border: 1px solid darkkhaki;
    border-radius: 4px;
    padding: 5px;
    margin: 0 auto 5px auto;
}
---

## nav-bar-style
/* --- nav-bar TODO: rydde opp litt her? --- */
nav {
    margin: 0;
    padding: 0;
}
nav ul {
    list-style-type: none;
    margin-bottom: 1em;
    padding: 0;
    background-color: lightsteelblue;
    display:flex;
}
nav ul li {
    margin: 0;
    padding: 0;
}
nav ul li a {
    display: block;
    color: darkslateblue;
    padding: 14px;
    text-decoration: none;
}
nav ul li a:hover {
    background-color: steelblue;
}
/* ---------------------------------------- */