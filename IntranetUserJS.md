## Lainaus ja palautus

### Suositeltavat

Muuttunut versioon 23.11
```
/// ALKU ///
// Alt+P tulostaa pikakuitin (tämän päivän lainat) lainaussivulla
$(document).ready(function(){
  if (window.location.pathname == '/cgi-bin/koha/circ/circulation.pl') {
    window.addEventListener("keydown", function (event) {
      if (event.altKey && event.key === "p") {
        window.open("/cgi-bin/koha/members/printslip.pl?borrowernumber=" + borrowernumber + "&amp;print=issueqslip", "printwindow");
      }
    });
  }
});
/// LOPPU ///
```


### Vapaaehtoiset

```
///ALKU///
// Piilottaa 'Other names' kentän valituille asiakastyypeille (categorycode) muokkauslomakkeilla (add, modify, duplicate)
$(document).ready(function () {
  if ( window.location.pathname == '/cgi-bin/koha/members/memberentry.pl' ) {
    var categories = ["YHTEISO", "KAUKOLAINA"];
    if ( ( window.location.search.includes('?op=add') && categories.some(cat => window.location.search.includes(cat)) ) || ( ( window.location.search.includes('?op=modify') || window.location.search.includes('?op=duplicate') ) && categories.some(cat => $('.patroncategory')[0].innerHTML.includes(cat)) ) ) {
      $('#othernames').attr('disabled', 'disabled');
      // Piilottaa li-elementin, jonka sisällä on label ja input
      $('#othernames').parent().hide();
    }
  }
});
///LOPPU///
```