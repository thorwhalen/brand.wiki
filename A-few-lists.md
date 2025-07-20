A few lists of available names

## C1-V-C2-V-C3-V (cvcvcv, same vowel) 

```python
from brand.base import *
from brand.base import _get_name_generator

def try_some_cvcvcvs(
    store: StoreType = DFLT_ROOT_DIR,
    name_generator: Union[Callable, str, Iterable] = all_cvcvcv,
    filt: Callable = few_uniques,
    same_line_print: bool = False,
):

    name_generator = _get_name_generator(name_generator)
    store = get_store(store)
    _already_checked = set(already_checked_names(store))
    names = sorted(filter(lambda name: name not in _already_checked and filt(name), name_generator()))
    print(f"{len(names)} names will be checked...")
    print("--------------------------------------------------------------------------")
    process_names(names, store, same_line_print=same_line_print)
    new_names = store['available_names.p']
    return new_names

    
```

```py
from brand.base import get_store, DFLT_ROOT_DIR
from lkj import wrapped_print

store = get_store(DFLT_ROOT_DIR)
new_names = store['available_names.p']
wrapped_print(sorted(new_names), sep=' ')
```

```
bacafa bacaha bacaqa bacawa bafaga bafaha bafaja bafaqa bafaxa bagaqa bahapa
bahaqa bahaxa bajaqa bajaza bakaqa bakaxa bamaqa bapaqa bapata bapava bapawa
bapaxa bapaza baqata baqava baqawa baqaxa baqaza basaxa bawaxa bawaza baxaza
bedefe befege befele befeme befere befese befeve befewe befeze begeme begeve
begewe begeze bemene bemepe bemese bepere bepese bepeve bepewe bepeze berewe
bereze beseve beseze bevewe beweze bifigi bifili bifimi bifipi bifivi bifiwi
bifizi biliwi bimipi bimiri bimizi binipi biniwi bipiri bipisi bipiwi birivi
biriwi bisizi biviwi bofopo bofovo bofowo bofozo bogowo bopovo bopozo budufu
budumu budupu buduvu buduwu buduzu bufugu bufulu bufumu bufunu bufupu bufuru
bufusu bufuvu bufuzu bugunu bugusu buguvu bulupu buluru buluwu buluzu bumupu
bumuru bumuvu bumuwu bumuzu bunupu bunusu bunuvu bunuwu bupuru bupusu bupuvu
bupuwu bupuzu buruvu busuvu busuwu butuvu butuwu butuzu buvuwu buvuzu buwuzu
bydygy bydymy bydyny bydypy bydyry bydysy bydyty bydyvy bydywy byfygy byfyly
byfymy byfyny byfypy byfyry byfysy byfyty byfyvy byfywy byfyzy bygyly bygymy
bygyny bygypy bygyry bygysy bygyty bygyvy bygywy bygyzy bylymy bylyny bylypy
bylyry bylysy bylyty bylyvy bylywy bylyzy bymyny bymypy bymyry bymyty bymyvy
bymywy bymyzy bynypy bynyry bynysy bynyty bynyvy bynywy bynyzy bypyry bypysy
bypyty bypyvy bypywy bypyzy byrysy byryty byryvy byrywy byryzy bysyvy bysywy
bysyzy bytyvy bytywy bytyzy byvywy byvyzy bywyzy cadafa cadaqa cafaga cafaha
cafaja cafaqa cafava cafawa cafaxa cagaha cagaja cagaka cagapa cagaqa cagawa
cagaxa cagaza cahaja cahaka cahaqa cahata cahaxa cahaza cajaqa cajawa cajaxa
cajaza cakapa cakaqa cakaxa calaqa camaqa capawa caqara caqasa caqata caqava
caqawa caqaxa caqaza cavawa cawaxa caxaza dafapa dafaxa dagaka dagaqa dagaxa
dahaqa dahawa dahaxa dajaqa dajaxa dajaza dakaqa dakaxa dalaqa damaqa dapaqa
dapaxa daqasa daqata daqava daqawa daqaxa daqaza dasaxa davawa dawaxa daxaza
defege defeme defepe defese defeve defewe defeze degeme degepe degeze delewe
demewe denepe denewe depeve depewe depeze derewe difigi difiri difisi difivi
difiwi diliwi dimipi dimiwi dinipi diniri diniwi dipiri dipivi dipiwi diriti
dirivi diriwi disiwi diviwi dofovo dofowo dofozo dopowo dopozo dorowo dotowo
dovowo dowozo dufugu dufunu dufupu dufutu dufuvu dufuwu dufuzu dugupu dugusu
dugutu duguvu duguwu duguzu dulumu dulunu dulupu duluru dulusu duluvu duluwu
duluzu dumunu dumupu dumuru dumusu dumutu dumuvu dumuzu dunupu dunuru dunusu
dunutu dunuvu dunuwu dunuzu dupuru dupusu dupuvu dupuwu dupuzu durutu duruvu
duruwu dusutu dusuvu dusuwu dusuzu dutuvu dutuzu duvuwu duvuzu duwuzu dyfyny
dyfypy dyfyry dyfyty dyfyvy dyfywy dyfyzy dygyly dygymy dygyny dygypy dygyry
dygysy dygyvy dygywy dygyzy dylypy dylyry dylysy dylyty dylyvy dylywy dylyzy
dymyny dymypy dymyry dymysy dymyty dymyvy dymywy dymyzy dynypy dynyry dynysy
dynyty dynyvy dynywy dynyzy dypyry dypysy dypyty dypyvy dypywy dypyzy dyrysy
dyryty dyryvy dyrywy dyryzy dysyty dysyvy dysywy dytyvy dyvywy dyvyzy dywyzy
fagaha fagaja fagaka fagaqa fagaxa fagaza fahaja fahapa fahaqa fahava fajaka
fajapa fajaqa fajawa fajaxa fakapa fakaqa fakava falaqa famawa fanaqa fapaqa
fapava fapawa fapaxa fapaza faqasa faqata faqava faqawa faqaxa faqaza fataxa
favawa fawaxa faxaza fegeme fegepe fegere fegese fegete fegeve fegewe fegeze
felewe feleze femese femewe femeze feneve fenewe fepere fepeve fepewe fepeze
ferewe feseve fesewe feseze feteze fevewe feveze feweze figipi figisi figivi
figiwi figizi filiwi fimipi fimiri fimivi fimizi fipiri fipisi fipivi fipizi
firiti firiwi fisiti fisivi fisiwi fisizi fitiwi fiviwi fivizi fiwizi fogomo
fogopo fogovo fogowo foporo fopovo fopowo fopozo fosowo fosozo fovowo fowozo
fugunu fuguvu fulunu fuluzu fumupu fumuru fumusu fumutu fumuvu fumuzu funupu
funusu funutu funuvu funuwu funuzu fupuru fupusu fupuvu fupuwu fupuzu furuvu
furuzu fusutu fusuvu fusuwu fusuzu futuvu fuvuwu fuvuzu fygymy fygyny fygypy
fygyry fygysy fygyvy fygywy fygyzy fylyny fylypy fylyry fylyty fylyvy fylyzy
fymyny fymypy fymyry fymysy fymyty fymyvy fymywy fynypy fynyry fynyvy fynywy
fynyzy fypyry fypysy fypyty fypyvy fypywy fypyzy fyrysy fyryty fyryvy fyrywy
fyryzy fysyty fysyvy fysywy fysyzy fytyvy fytywy fytyzy fyvywy fyvyzy gahaqa
gahava gahaxa gahaza gajapa gajaqa gajata gajawa gajaxa gajaza gakapa gakaqa
gakava gakawa gakaxa galaqa gamaqa ganaqa gapaqa gapaxa gapaza gaqara gaqasa
gaqata gaqava gaqawa gaqaxa gaqaza gasaxa gasaza gataza gavawa gawaxa gaxaza
gelepe gemepe gemewe gepere gepese gepeve gepeze gerewe gereze geseve gesewe
gevewe gilipi giliri gimivi giniwi ginizi gipivi gipiwi giriti giriwi girizi
gisiti gisivi gisiwi gisizi gitiwi gitizi giviwi giwizi gomowo gosowo govowo
guluvu gumunu gumupu gumuru gumuvu gumuzu gunupu gunusu gunutu gunuvu gunuwu
gunuzu gupusu guputu gupuvu gupuwu gupuzu gusutu gusuvu gusuzu gutuvu gutuwu
gutuzu guvuwu guvuzu guwuzu gylymy gylyny gylypy gylyry gylysy gylyty gylyvy
gylywy gylyzy gymypy gymyry gymysy gymyty gymyvy gynypy gynyry gynyty gynyvy
gynywy gynyzy gypyry gypysy gypyvy gypywy gypyzy gyrysy gyryty gyryvy gyrywy
gyryzy gysyvy gysywy gytyvy gytywy gyvywy gyvyzy gywyzy hajapa hajata hajava
hakaxa hapaqa hapawa hapaza haqara haqasa haqata haqawa haqaxa haqaza haraxa
hasaxa hasaza haxaza jakaqa jakaxa jamaqa lemepe lemeve lenepe lepese lepeve
lepewe lerewe lereze lesewe leseze letewe leteze levewe leveze leweze limiwi
linipi liniwi linizi lipivi lipiwi lirivi liriwi litiwi liviwi lopozo lowozo
lumupu lumuru lumuvu lunupu lunuru lunusu lunutu lunuvu lunuwu lupuru lupuvu
lupuwu lupuzu lurusu lurutu luruvu luruwu luruzu lusutu lusuvu lusuwu lusuzu
lutuvu lutuzu luvuwu luwuzu lymyny lymyry lymyvy lymyzy lynypy lynyry lynysy
lynyty lynyvy lynywy lynyzy lypyry lypysy lypyty lypyvy lypywy lypyzy lyrysy
lyryty lyryvy lyryzy lysyvy lysywy lytyvy lyvywy lyvyzy mepere mepeve mepewe
mepeze meseve mesewe meseze mevewe meveze meweze mipivi mipizi miriwi mitiwi
miviwi mopozo mowozo munupu munusu munuvu munuwu munuzu mupuru mupusu mupuvu
mupuwu mupuzu murusu murutu muruvu muruzu musuvu musuzu mutuvu mutuwu muvuzu
muwuzu mynypy mynyry mynyvy mynywy mynyzy mypyry mypysy mypyvy mypywy mypyzy
myrysy myryty myryvy myrywy myryzy mysyvy mytyvy mytywy myvywy myvyzy mywyzy
nepese nepeve nepewe nepeze nerewe neveze nipivi nipiwi nipizi nirisi nirivi
nirizi nisiti nisiwi nisizi nitiwi nitizi niviwi niwizi nopowo norowo nosozo
notowo nupuru nupusu nuputu nupuvu nupuzu nurusu nurutu nuruwu nuruzu nusuvu
nusuwu nutuvu nutuzu nuvuwu nuvuzu nuwuzu nypyry nypysy nypyty nypyvy nypywy
nypyzy nyrysy nyryty nyryvy nyrywy nyryzy nysyvy nysywy nysyzy nytyvy nytywy
nytyzy nyvywy nyvyzy nywyzy pasaza pavawa pawaza perewe pesewe peseze pevewe
peveze peweze piriwi pisivi pisizi pitizi piviwi pivizi piwizi porowo posowo
posozo povowo powozo purusu puruvu puruwu puruzu pusutu pusuvu putuvu putuwu
putuzu puvuwu puvuzu puwuzu pyrysy pyryvy pyrywy pyryzy pysyty pysyvy pysywy
pytyvy pytywy pyvywy pyvyzy pywyzy rasaza ravawa retewe reteze reweze risiwi
risizi ritiwi riwizi rosowo rosozo rovowo rusuvu rusuwu rusuzu rutuwu rutuzu
ruvuwu ruvuzu ruwuzu rysyty rysyvy rysywy rysyzy rytyvy rytywy rytyzy ryvywy
ryvyzy rywyzy setewe seveze siviwi sivizi siwizi sutuvu sutuzu suvuwu suvuzu
suwuzu sytyvy syvywy syvyzy sywyzy tavawa tevewe teveze teweze tiviwi tovowo
towozo tuvuwu
```

