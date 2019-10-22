# 1.
### a)
Vegna þess að það hættir að leita um leið og það finnur eitthvað.

### b)
https://developer.mozilla.org seigir að ástæðan fyrir e. Whitespace nodes er svo að e. browser getur haldið "e. formating" og til þess að "white-space: pre", CSS setting sem ákveður það að line break stafir ("/n") eru sýndir á vefinum, virkar.

### c)
HTMLCollection er það sem er skilað ef kallað er á t.d. getElementsByClassName. HTMLCollection geymir í raun bara lista af e. live elements frá e. DOM-innu, sem hagar sér mjög líkt array. Live þíðir að um leið og element-ið breytist í DOM-inu, breytist breytan í kóðanum.
Nodelist getur skilað öllum gerðum af DOM Object, sem er kallað Node. Nodelist getur verið static eða live, það fer eftir hvernig þú býr það til; T.d. Node.childNodes skilar live NodeList, og document.querySelectorAll() skilar static NodeList.

### d)
event er reyndar ekki að kalla á function-ið, það er að kalla breytu í EventListener, preventDefault() kemur í veg fyrir það sem gerist vanalega, það eru til uncancelable event sem preventDefault() virkar ekki á. Það er hægt að gera event uncancelable með því að gera cancelable: false.

### e)
AddEventListener getur léttilega breitt röðinni sem event gerast me "useCapture" breytunni. 

### f)
true þíðir að event-ið er sett efst á run lista vefsíðunar, false er default og þíðir að event-ið er sett á bottninn á listanum.

### g)

let Person = {

 name: 'Sam',

 sayName: function(){

 console.log('My name is '+ this.name);

 }

};

buttonEl.addEventListener('click', Person.sayName.bind(Person));