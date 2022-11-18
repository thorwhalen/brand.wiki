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
    names = sorted(set(filter(filt, name_generator())) - already_checked_names(store))
    print(f"{len(names)} names will be checked...")
    print("--------------------------------------------------------------------------")
    process_names(names, store, same_line_print=same_line_print)
```

```
bacafa bacaga bacaha bacaqa bacawa bafaga bafaha bafaja bafaqa bafaxa bagaja bagaqa bagaxa bahaka bahapa bahaqa bahaxa bajaqa 
bajaza bakaqa bakaxa bamaqa bapaqa bapata bapava bapawa bapaxa bapaza baqata baqava baqawa baqaxa baqaza basaxa bawaxa bawaza 
baxaza bedefe bedeme bedete befege befele befeme befere befese befete befeve befewe befeze begeme begeve begewe begeze bemene 
bemepe bemese bemeve bepere bepese bepeve bepewe bepeze berese berewe bereze beseve beseze bevewe beweze bidiwi bifigi bifili 
bifimi bifipi bifiri bifivi bifiwi bifizi bigizi biliwi bimipi bimiri bimivi bimizi binipi biniwi bipiri bipisi bipiwi birivi 
biriwi birizi bisizi biviwi biwizi bofopo bofovo bofowo bofozo bogopo bogowo bopovo bopozo bowozo budufu budumu budupu buduvu 
buduwu buduzu bufugu bufulu bufumu bufunu bufupu bufuru bufusu bufuvu bufuzu bugunu bugusu buguvu bulupu buluru buluwu buluzu 
bumupu bumuru bumutu bumuvu bumuwu bumuzu bunupu bunusu bunuvu bunuwu bunuzu bupuru bupusu bupuvu bupuwu bupuzu buruvu busuvu 
busuwu butuvu butuwu butuzu buvuwu buvuzu buwuzu bydyfy bydygy bydymy bydyny bydypy bydyry bydysy bydyty bydyvy bydywy byfygy 
byfyly byfymy byfyny byfypy byfyry byfysy byfyty byfyvy byfywy byfyzy bygyly bygymy bygyny bygypy bygyry bygysy bygyty bygyvy 
bygywy bygyzy bylymy bylyny bylypy bylyry bylysy bylyty bylyvy bylywy bylyzy bymyny bymypy bymyry bymyty bymyvy bymywy bymyzy 
bynypy bynyry bynysy bynyty bynyvy bynywy bynyzy bypyry bypysy bypyty bypyvy bypywy bypyzy byrysy byryty byryvy byrywy byryzy 
bysyvy bysywy bysyzy bytyvy bytywy bytyzy byvywy byvyzy bywyzy cadafa cadaha cadaqa cadawa cafaga cafaha cafaja cafaqa cafava 
cafawa cafaxa cagaha cagaja cagaka cagana cagapa cagaqa cagawa cagaxa cagaza cahaja cahaka cahaqa cahata cahaxa cahaza cajaqa 
cajata cajawa cajaxa cajaza cakapa cakaqa cakaxa calaqa camaqa canaqa capaqa capawa caqara caqasa caqata caqava caqawa caqaxa 
caqaza cavawa cawaxa caxaza dafaja dafapa dafava dafaxa dagaka dagaqa dagaxa dahaqa dahawa dahaxa dajaka dajaqa dajaxa dajaza 
dakaqa dakaxa dalaqa damaqa dapaqa dapaxa dapaza daqasa daqata daqava daqawa daqaxa daqaza dasaxa davawa dawaxa daxaza defege 
defeme defepe defese defeve defewe defeze degeme degepe degeze delewe demewe denepe denewe depese depete depeve depewe depeze 
derewe deteze difigi difipi difiri difisi difivi difiwi diliwi dimipi dimiwi dinipi diniri diniwi dipiri dipivi dipiwi diriti 
dirivi diriwi dirizi disiwi ditiwi diviwi dofovo dofowo dofozo dopowo dopozo dorowo dotowo dovowo dowozo dufugu dufunu dufupu 
dufuru dufusu dufutu dufuvu dufuwu dufuzu dugumu dugupu dugusu dugutu duguvu duguwu duguzu dulumu dulunu dulupu duluru dulusu 
duluvu duluwu duluzu dumunu dumupu dumuru dumusu dumutu dumuvu dumuzu dunupu dunuru dunusu dunutu dunuvu dunuwu dunuzu dupuru 
dupusu dupuvu dupuwu dupuzu durutu duruvu duruwu dusutu dusuvu dusuwu dusuzu dutuvu dutuzu duvuwu duvuzu duwuzu dyfyny dyfypy 
dyfyry dyfyty dyfyvy dyfywy dyfyzy dygyly dygymy dygyny dygypy dygyry dygysy dygyvy dygywy dygyzy dylypy dylyry dylysy dylyty 
dylyvy dylywy dylyzy dymyny dymypy dymyry dymysy dymyty dymyvy dymywy dymyzy dynypy dynyry dynysy dynyty dynyvy dynywy dynyzy 
dypyry dypysy dypyty dypyvy dypywy dypyzy dyrysy dyryty dyryvy dyrywy dyryzy dysyty dysyvy dysywy dytyvy dytywy dytyzy dyvywy 
dyvyzy dywyzy fagaha fagaja fagaka fagaqa fagava fagawa fagaxa fagaza fahaja fahapa fahaqa fahava fajaka fajapa fajaqa fajasa 
fajawa fajaxa fakapa fakaqa fakava falaqa famaqa famawa fanaqa fapaqa fapava fapawa fapaxa fapaza faqasa faqata faqava faqawa 
faqaxa faqaza fasawa fasaza fataxa favawa fawaxa faxaza fegele fegeme fegepe fegere fegese fegete fegeve fegewe fegeze felese 
felete felewe feleze femese femewe femeze fenepe fenete feneve fenewe fepere fepeve fepewe fepeze fereve ferewe fereze feseve 
fesewe feseze feteve feteze fevewe feveze feweze figili figipi figiri figisi figivi figiwi figizi filiwi fimipi fimiri fimivi 
fimiwi fimizi fipiri fipisi fipivi fipizi firisi firiti firivi firiwi firizi fisiti fisivi fisiwi fisizi fitiwi fiviwi fivizi 
fiwizi fogomo fogopo fogovo fogowo fomowo fonowo fonozo foporo fopovo fopowo fopozo fosowo fosozo fovowo fowozo fugunu fugusu 
fuguvu fulunu fuluru fuluzu fumupu fumuru fumusu fumutu fumuvu fumuzu funupu funuru funusu funutu funuvu funuwu funuzu fupuru 
fupusu fupuvu fupuwu fupuzu furuvu furuzu fusutu fusuvu fusuwu fusuzu futuvu futuzu fuvuwu fuvuzu fygymy fygyny fygypy fygyry 
fygysy fygyvy fygywy fygyzy fylyny fylypy fylyry fylyty fylyvy fylyzy fymyny fymypy fymyry fymysy fymyty fymyvy fymywy fynypy 
fynyry fynyvy fynywy fynyzy fypyry fypysy fypyty fypyvy fypywy fypyzy fyrysy fyryty fyryvy fyrywy fyryzy fysyty fysyvy fysywy 
fysyzy fytyvy fytywy fytyzy fyvywy fyvyzy gahaqa gahava gahaxa gahaza gajapa gajaqa gajata gajawa gajaxa gajaza gakapa gakaqa 
gakava gakawa gakaxa galaqa gamaqa ganaqa gapaqa gapaxa gapaza gaqara gaqasa gaqata gaqava gaqawa gaqaxa gaqaza gasaxa gasaza 
gataza gavawa gawaxa gaxaza gelepe gemepe gemese gemewe gepere gepese gepeve gepeze gerewe gereze geseve gesewe geseze gevewe 
gilimi gilipi giliri gimipi gimivi giniwi ginizi gipivi gipiwi giriti girivi giriwi girizi gisiti gisivi gisiwi gisizi gitiwi 
gitizi giviwi giwizi gomowo gorowo gosowo govowo guluru guluvu gumunu gumupu gumuru gumuvu gumuzu gunupu gunusu gunutu gunuvu 
gunuwu gunuzu gupusu guputu gupuvu gupuwu gupuzu gusutu gusuvu gusuzu gutuvu gutuwu gutuzu guvuwu guvuzu guwuzu gylymy gylyny 
gylypy gylyry gylysy gylyty gylyvy gylywy gylyzy gymypy gymyry gymysy gymyty gymyvy gynypy gynyry gynyty gynyvy gynywy gynyzy 
gypyry gypysy gypyty gypyvy gypywy gypyzy gyrysy gyryty gyryvy gyrywy gyryzy gysyvy gysywy gytyvy gytywy gyvywy gyvyzy gywyzy 
hajapa hajata hajava hajaza hakaqa hakaxa hanaqa hapaqa hapawa hapaza haqara haqasa haqata haqawa haqaxa haqaza haraxa hasaxa 
hasaza haxaza jakaqa jakaxa jamaqa janaqa lavawa lemepe lemeve lenepe lenewe leneze lepese lepeve lepewe lerete lerewe lereze 
lesewe leseze letewe leteze levewe leveze leweze limiwi linipi liniri liniwi linizi lipiri lipivi lipiwi lirivi liriwi litiwi 
liviwi lopovo lopozo lowozo lumupu lumuru lumuvu lumuwu lumuzu lunupu lunuru lunusu lunutu lunuvu lunuwu lupuru lupuvu lupuwu 
lupuzu lurusu lurutu luruvu luruwu luruzu lusutu lusuvu lusuwu lusuzu lutuvu lutuzu luvuwu luvuzu luwuzu lymyny lymyry lymyvy 
lymyzy lynypy lynyry lynysy lynyty lynyvy lynywy lynyzy lypyry lypysy lypyty lypyvy lypywy lypyzy lyrysy lyryty lyryvy lyryzy 
lysyvy lysywy lytyvy lyvywy lyvyzy mepere mepeve mepewe mepeze meseve mesewe meseze mevewe meveze meweze mipiti mipivi mipiwi 
mipizi miriwi mitiwi miviwi mopovo mopozo mosowo mowozo munupu munusu munuvu munuwu munuzu mupuru mupusu muputu mupuvu mupuwu 
mupuzu murusu murutu muruvu muruzu musuvu musuzu mutuvu mutuwu muvuwu muvuzu muwuzu mynypy mynyry mynyvy mynywy mynyzy mypyry 
mypysy mypyty mypyvy mypywy mypyzy myrysy myryty myryvy myrywy myryzy mysyvy mysywy mytyvy mytywy mytyzy myvywy myvyzy mywyzy 
napawa nepese nepeve nepewe nepeze nerete nerewe neseze nevewe neveze neweze nipivi nipiwi nipizi nirisi nirivi nirizi nisiti 
nisiwi nisizi nitivi nitiwi nitizi niviwi niwizi noposo nopowo norowo nosozo notowo novowo nowozo nupuru nupusu nuputu nupuvu 
nupuzu nurusu nurutu nuruvu nuruwu nuruzu nusuvu nusuwu nusuzu nutuvu nutuwu nutuzu nuvuwu nuvuzu nuwuzu nypyry nypysy nypyty 
nypyvy nypywy nypyzy nyrysy nyryty nyryvy nyrywy nyryzy nysyty nysyvy nysywy nysyzy nytyvy nytywy nytyzy nyvywy nyvyzy nywyzy 
pasaza pavawa pawaza pereve perewe pesewe peseze petewe pevewe peveze peweze pirivi piriwi pisivi pisizi pitizi piviwi pivizi 
piwizi porowo posowo posozo povowo powozo purusu purutu puruvu puruwu puruzu pusutu pusuvu putuvu putuwu putuzu puvuwu puvuzu 
puwuzu pyrysy pyryvy pyrywy pyryzy pysyty pysyvy pysywy pytyvy pytywy pyvywy pyvyzy pywyzy rasawa rasaza rataza ravawa retewe 
reteze reweze risiwi risizi ritiwi ritizi riviwi riwizi rosowo rosozo rovowo rusuvu rusuwu rusuzu rutuwu rutuzu ruvuwu ruvuzu 
ruwuzu rysyty rysyvy rysywy rysyzy rytyvy rytywy rytyzy ryvywy ryvyzy rywyzy setewe seveze siviwi sivizi siwizi sovowo sutuvu 
sutuzu suvuwu suvuzu suwuzu sytyvy syvywy syvyzy sywyzy tavawa tawaza tevewe teveze teweze tiviwi tivizi tovowo tovozo towozo 
tuvuwu
```

