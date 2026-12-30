# PoE 2 + Tableau - пет-проект по анализу цен

## Контекст и задача
Собрать данные о ценах на уникальные предметы Path of Exile 2 и построить дашборд для анализа цен, объёмов и динамики за 7 дней.

## Моя роль
Аналитик данных: настройка сбора (Apify), очистка/обработка, визуализация в Tableau.

## Что сделано
- Настроен сбор данных через Apify Actor (`pshivam/path-of-exile-prices-scraper`)
- Подготовлены датасеты и дашборд в Tableau:
  - Цена в хаосах (с разбивкой corrupted true/false)
  - Объём выставленных на продажу предметов
  - Динамика изменения цен за 7 дней (`priceChange7d`)

## Стек
Apify, JSON/CSV, SQL/Python (обработка), Tableau

## Выводы
Полный ETL-пайплайн от сырых данных poe.ninja до визуализации позволяет быстро выделять топ-предметы, аномалии и резкие изменения цен; тонкие листинги требуют аккуратной фильтрации.

## Как посмотреть 
- Скриншоты дашборда: `01_Price_Chaos.png`, `02_Volume_Listings.png`, `03_Price_Change_7d.png`
- Исходник книги: `source/POE2.twb` (требуется Tableau Desktop для открытия)
- Описание ETL: `02_ETL_Description.md`


<img width="1280" height="337" alt="01_Price_Chaos" src="https://github.com/user-attachments/assets/944d1da1-cf62-4ae3-b8b3-6039807a35a8" />
<img width="1280" height="352" alt="02_Volume_Listings" src="https://github.com/user-attachments/assets/e1ab51c0-8e14-4d23-ab3c-2535d295c007" />
<img width="1280" height="353" alt="03_Price_Change_7d" src="https://github.com/user-attachments/assets/fc0e4137-38b3-42d1-83db-5ac0222541cc" />


[02_ETL_Description.docx](https://github.com/user-attachments/files/37002514/02_ETL_Description.docx)

<?xml version='1.0' encoding='utf-8' ?>

<!-- build 20263.26.1120.1648                               -->
<workbook _.fcp.WorkbookFingerprinting.true...author-id='8bc5424b9b47d1c26d1d55c64f3b12825da28f3152daac31fbac36dfb7fba9e3' _.fcp.WorkbookFingerprinting.true...creator-author-id='8bc5424b9b47d1c26d1d55c64f3b12825da28f3152daac31fbac36dfb7fba9e3' _.fcp.WorkbookFingerprinting.true...creator-license-type='public' _.fcp.WorkbookFingerprinting.true...creator-machine-id='8bc5424b9b47d1c26d1d55c64f3b12825da28f3152daac31fbac36dfb7fba9e3' _.fcp.WorkbookFingerprinting.true...license-type='public' _.fcp.WorkbookFingerprinting.true...machine-id='8bc5424b9b47d1c26d1d55c64f3b12825da28f3152daac31fbac36dfb7fba9e3' original-version='18.1' source-build='2026.3.2 (20263.26.1120.1648)' source-platform='win' version='18.1' xmlns:user='http://www.tableausoftware.com/xml/user'>
  <document-format-change-manifest>
    <AnimationOnByDefault />
    <IntuitiveSorting />
    <IntuitiveSorting_SP2 />
    <MarkAnimation />
    <ObjectModelEncapsulateLegacy />
    <ObjectModelExtractV2 />
    <ObjectModelTableType />
    <SchemaViewerObjectModel />
    <SheetIdentifierTracking />
    <VConnDownstreamExtractsWithWarnings />
    <WindowsPersistSimpleIdentifiers />
    <_.fcp.WorkbookFingerprinting.true...WorkbookFingerprinting />
  </document-format-change-manifest>
  <preferences>
    <preference name='ui.encoding.shelf.height' value='24' />
    <preference name='ui.shelf.height' value='26' />
  </preferences>
  <datasources>
    <datasource caption='Data (dataset_path-of-exile-prices-scraper_2026-12-03_08-11-28-139)' inline='true' name='federated.16idct418riecw1av8lee103buwh' version='18.1'>
      <connection class='federated'>
        <named-connections>
          <named-connection caption='dataset_path-of-exile-prices-scraper_2026-12-03_08-11-28-139' name='excel-direct.12hykop101531f16xs61k0pf4jfp'>
            <connection class='excel-direct' cleaning='no' compat='no' dataRefreshTime='' filename='C:/Users/Daniil/Downloads/dataset_path-of-exile-prices-scraper_2026-12-03_08-11-28-139.xlsx' interpretationMode='0' password='' server='' validate='no' />
          </named-connection>
        </named-connections>
        <relation connection='excel-direct.12hykop101531f16xs61k0pf4jfp' name='Data' table='[Data$]' type='table'>
          <columns gridOrigin='A1:AG901:no:A1:AG901:0' header='yes' outcome='2'>
            <column datatype='string' name='baseType' ordinal='0' />
            <column datatype='string' name='bestPairCurrency' ordinal='1' />
            <column datatype='string' name='bestPairRate' ordinal='2' />
            <column datatype='string' name='category' ordinal='3' />
            <column datatype='real' name='chaosValue' ordinal='4' />
            <column datatype='string' name='corrupted' ordinal='5' />
            <column datatype='string' name='detailsId' ordinal='6' />
            <column datatype='real' name='divineValue' ordinal='7' />
            <column datatype='real' name='exaltedValue' ordinal='8' />
            <column datatype='string' name='explicitModifiers' ordinal='9' />
            <column datatype='string' name='game' ordinal='10' />
            <column datatype='string' name='gemLevel' ordinal='11' />
            <column datatype='string' name='gemQuality' ordinal='12' />
            <column datatype='string' name='icon' ordinal='13' />
            <column datatype='string' name='id' ordinal='14' />
            <column datatype='string' name='implicitModifiers' ordinal='15' />
            <column datatype='string' name='itemClass' ordinal='16' />
            <column datatype='string' name='itemType' ordinal='17' />
            <column datatype='string' name='league' ordinal='18' />
            <column datatype='integer' name='levelRequired' ordinal='19' />
            <column datatype='string' name='links' ordinal='20' />
            <column datatype='integer' name='listingCount' ordinal='21' />
            <column datatype='string' name='mapTier' ordinal='22' />
            <column datatype='string' name='name' ordinal='23' />
            <column datatype='string' name='observations' ordinal='24' />
            <column datatype='real' name='priceChange7d' ordinal='25' />
            <column datatype='string' name='primaryCurrency' ordinal='26' />
            <column datatype='real' name='primaryValue' ordinal='27' />
            <column datatype='string' name='recordType' ordinal='28' />
            <column datatype='string' name='scrapedAt' ordinal='29' />
            <column datatype='string' name='sourceUrl' ordinal='30' />
            <column datatype='string' name='variant' ordinal='31' />
            <column datatype='string' name='volume' ordinal='32' />
          </columns>
        </relation>
        <metadata-records>
          <metadata-record class='capability'>
            <remote-name />
            <remote-type>0</remote-type>
            <parent-name>[Data]</parent-name>
            <remote-alias />
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <attributes>
              <attribute datatype='integer' name='context'>0</attribute>
              <attribute datatype='string' name='gridOrigin'>&quot;A1:AG901:no:A1:AG901:0&quot;</attribute>
              <attribute datatype='boolean' name='header'>true</attribute>
              <attribute datatype='integer' name='outcome'>2</attribute>
            </attributes>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>baseType</remote-name>
            <remote-type>130</remote-type>
            <local-name>[baseType]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>baseType</remote-alias>
            <ordinal>0</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>bestPairCurrency</remote-name>
            <remote-type>130</remote-type>
            <local-name>[bestPairCurrency]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>bestPairCurrency</remote-alias>
            <ordinal>1</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>bestPairRate</remote-name>
            <remote-type>130</remote-type>
            <local-name>[bestPairRate]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>bestPairRate</remote-alias>
            <ordinal>2</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>category</remote-name>
            <remote-type>130</remote-type>
            <local-name>[category]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>category</remote-alias>
            <ordinal>3</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>chaosValue</remote-name>
            <remote-type>5</remote-type>
            <local-name>[chaosValue]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>chaosValue</remote-alias>
            <ordinal>4</ordinal>
            <local-type>real</local-type>
            <aggregation>Sum</aggregation>
            <precision>15</precision>
            <contains-null>true</contains-null>
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;R8&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>corrupted</remote-name>
            <remote-type>130</remote-type>
            <local-name>[corrupted]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>corrupted</remote-alias>
            <ordinal>5</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>detailsId</remote-name>
            <remote-type>130</remote-type>
            <local-name>[detailsId]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>detailsId</remote-alias>
            <ordinal>6</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>divineValue</remote-name>
            <remote-type>5</remote-type>
            <local-name>[divineValue]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>divineValue</remote-alias>
            <ordinal>7</ordinal>
            <local-type>real</local-type>
            <aggregation>Sum</aggregation>
            <precision>15</precision>
            <contains-null>true</contains-null>
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;R8&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>exaltedValue</remote-name>
            <remote-type>5</remote-type>
            <local-name>[exaltedValue]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>exaltedValue</remote-alias>
            <ordinal>8</ordinal>
            <local-type>real</local-type>
            <aggregation>Sum</aggregation>
            <precision>15</precision>
            <contains-null>true</contains-null>
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;R8&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>explicitModifiers</remote-name>
            <remote-type>130</remote-type>
            <local-name>[explicitModifiers]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>explicitModifiers</remote-alias>
            <ordinal>9</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>game</remote-name>
            <remote-type>130</remote-type>
            <local-name>[game]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>game</remote-alias>
            <ordinal>10</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>gemLevel</remote-name>
            <remote-type>130</remote-type>
            <local-name>[gemLevel]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>gemLevel</remote-alias>
            <ordinal>11</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>gemQuality</remote-name>
            <remote-type>130</remote-type>
            <local-name>[gemQuality]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>gemQuality</remote-alias>
            <ordinal>12</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>icon</remote-name>
            <remote-type>130</remote-type>
            <local-name>[icon]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>icon</remote-alias>
            <ordinal>13</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>id</remote-name>
            <remote-type>130</remote-type>
            <local-name>[id]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>id</remote-alias>
            <ordinal>14</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>implicitModifiers</remote-name>
            <remote-type>130</remote-type>
            <local-name>[implicitModifiers]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>implicitModifiers</remote-alias>
            <ordinal>15</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>itemClass</remote-name>
            <remote-type>130</remote-type>
            <local-name>[itemClass]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>itemClass</remote-alias>
            <ordinal>16</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>itemType</remote-name>
            <remote-type>130</remote-type>
            <local-name>[itemType]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>itemType</remote-alias>
            <ordinal>17</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>league</remote-name>
            <remote-type>130</remote-type>
            <local-name>[league]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>league</remote-alias>
            <ordinal>18</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>levelRequired</remote-name>
            <remote-type>20</remote-type>
            <local-name>[levelRequired]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>levelRequired</remote-alias>
            <ordinal>19</ordinal>
            <local-type>integer</local-type>
            <aggregation>Sum</aggregation>
            <contains-null>true</contains-null>
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;I8&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>links</remote-name>
            <remote-type>130</remote-type>
            <local-name>[links]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>links</remote-alias>
            <ordinal>20</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>listingCount</remote-name>
            <remote-type>20</remote-type>
            <local-name>[listingCount]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>listingCount</remote-alias>
            <ordinal>21</ordinal>
            <local-type>integer</local-type>
            <aggregation>Sum</aggregation>
            <contains-null>true</contains-null>
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;I8&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>mapTier</remote-name>
            <remote-type>130</remote-type>
            <local-name>[mapTier]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>mapTier</remote-alias>
            <ordinal>22</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>name</remote-name>
            <remote-type>130</remote-type>
            <local-name>[name]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>name</remote-alias>
            <ordinal>23</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>observations</remote-name>
            <remote-type>130</remote-type>
            <local-name>[observations]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>observations</remote-alias>
            <ordinal>24</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>priceChange7d</remote-name>
            <remote-type>5</remote-type>
            <local-name>[priceChange7d]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>priceChange7d</remote-alias>
            <ordinal>25</ordinal>
            <local-type>real</local-type>
            <aggregation>Sum</aggregation>
            <precision>15</precision>
            <contains-null>true</contains-null>
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;R8&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>primaryCurrency</remote-name>
            <remote-type>130</remote-type>
            <local-name>[primaryCurrency]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>primaryCurrency</remote-alias>
            <ordinal>26</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>primaryValue</remote-name>
            <remote-type>5</remote-type>
            <local-name>[primaryValue]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>primaryValue</remote-alias>
            <ordinal>27</ordinal>
            <local-type>real</local-type>
            <aggregation>Sum</aggregation>
            <precision>15</precision>
            <contains-null>true</contains-null>
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;R8&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>recordType</remote-name>
            <remote-type>130</remote-type>
            <local-name>[recordType]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>recordType</remote-alias>
            <ordinal>28</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>scrapedAt</remote-name>
            <remote-type>130</remote-type>
            <local-name>[scrapedAt]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>scrapedAt</remote-alias>
            <ordinal>29</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>sourceUrl</remote-name>
            <remote-type>130</remote-type>
            <local-name>[sourceUrl]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>sourceUrl</remote-alias>
            <ordinal>30</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>variant</remote-name>
            <remote-type>130</remote-type>
            <local-name>[variant]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>variant</remote-alias>
            <ordinal>31</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>volume</remote-name>
            <remote-type>130</remote-type>
            <local-name>[volume]</local-name>
            <parent-name>[Data]</parent-name>
            <remote-alias>volume</remote-alias>
            <ordinal>32</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LRU_RRU_S2' />
            <attributes>
              <attribute datatype='string' name='DebugRemoteType'>&quot;WSTR&quot;</attribute>
            </attributes>
            <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
          </metadata-record>
        </metadata-records>
      </connection>
      <aliases enabled='yes' />
      <column caption='Data' datatype='table' name='[__tableau_internal_object_id__].[Data_113682F9CEFB4146BB49630360246644]' role='measure' type='quantitative' />
      <column datatype='real' name='[chaosValue]' role='measure' type='quantitative' />
      <column datatype='string' name='[icon]' role='dimension' semantic-role='[URL]' type='nominal' />
      <column datatype='integer' name='[listingCount]' role='measure' type='quantitative' />
      <column datatype='real' name='[priceChange7d]' role='measure' type='quantitative' />
      <column-instance column='[__tableau_internal_object_id__].[Data_113682F9CEFB4146BB49630360246644]' derivation='Count' name='[__tableau_internal_object_id__].[cnt:Data_113682F9CEFB4146BB49630360246644:qk]' pivot='key' type='quantitative' />
      <column-instance column='[chaosValue]' derivation='Sum' name='[sum:chaosValue:qk]' pivot='key' type='quantitative' />
      <column-instance column='[listingCount]' derivation='Sum' name='[sum:listingCount:qk]' pivot='key' type='quantitative' />
      <column-instance column='[priceChange7d]' derivation='Sum' name='[sum:priceChange7d:qk]' pivot='key' type='quantitative' />
      <extract count='-1' enabled='true' object-id='' units='records' user-specific='false'>
        <connection access_mode='readonly' author-locale='en_US' class='hyper' dbname='C:/Users/Daniil/AppData/Local/Temp/TableauTemp/#TableauTemp_01fmmfd13ftcb10zxcauc1q3cf5n.hyper' default-settings='hyper' schema='Extract' sslmode='' tablename='Extract' update-time='12/03/2026 08:13:21 AM' username='tableau_internal_user'>
          <relation name='Extract' table='[Extract].[Extract]' type='table' />
          <metadata-records>
            <metadata-record class='column'>
              <remote-name>baseType</remote-name>
              <remote-type>129</remote-type>
              <local-name>[baseType]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>baseType</remote-alias>
              <ordinal>0</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>410</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>bestPairCurrency</remote-name>
              <remote-type>129</remote-type>
              <local-name>[bestPairCurrency]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>bestPairCurrency</remote-alias>
              <ordinal>1</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>bestPairRate</remote-name>
              <remote-type>129</remote-type>
              <local-name>[bestPairRate]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>bestPairRate</remote-alias>
              <ordinal>2</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>category</remote-name>
              <remote-type>129</remote-type>
              <local-name>[category]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>category</remote-alias>
              <ordinal>3</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>7</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>chaosValue</remote-name>
              <remote-type>5</remote-type>
              <local-name>[chaosValue]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>chaosValue</remote-alias>
              <ordinal>4</ordinal>
              <family>Data</family>
              <local-type>real</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>261</approx-count>
              <contains-null>true</contains-null>
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>corrupted</remote-name>
              <remote-type>129</remote-type>
              <local-name>[corrupted]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>corrupted</remote-alias>
              <ordinal>5</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>2</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>detailsId</remote-name>
              <remote-type>129</remote-type>
              <local-name>[detailsId]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>detailsId</remote-alias>
              <ordinal>6</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>479</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>divineValue</remote-name>
              <remote-type>5</remote-type>
              <local-name>[divineValue]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>divineValue</remote-alias>
              <ordinal>7</ordinal>
              <family>Data</family>
              <local-type>real</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>246</approx-count>
              <contains-null>true</contains-null>
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>exaltedValue</remote-name>
              <remote-type>5</remote-type>
              <local-name>[exaltedValue]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>exaltedValue</remote-alias>
              <ordinal>8</ordinal>
              <family>Data</family>
              <local-type>real</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>259</approx-count>
              <contains-null>true</contains-null>
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>explicitModifiers</remote-name>
              <remote-type>129</remote-type>
              <local-name>[explicitModifiers]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>explicitModifiers</remote-alias>
              <ordinal>9</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>596</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>game</remote-name>
              <remote-type>129</remote-type>
              <local-name>[game]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>game</remote-alias>
              <ordinal>10</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>gemLevel</remote-name>
              <remote-type>129</remote-type>
              <local-name>[gemLevel]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>gemLevel</remote-alias>
              <ordinal>11</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>gemQuality</remote-name>
              <remote-type>129</remote-type>
              <local-name>[gemQuality]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>gemQuality</remote-alias>
              <ordinal>12</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>icon</remote-name>
              <remote-type>129</remote-type>
              <local-name>[icon]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>icon</remote-alias>
              <ordinal>13</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>424</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>id</remote-name>
              <remote-type>129</remote-type>
              <local-name>[id]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>id</remote-alias>
              <ordinal>14</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>479</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>implicitModifiers</remote-name>
              <remote-type>129</remote-type>
              <local-name>[implicitModifiers]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>implicitModifiers</remote-alias>
              <ordinal>15</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>121</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>itemClass</remote-name>
              <remote-type>129</remote-type>
              <local-name>[itemClass]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>itemClass</remote-alias>
              <ordinal>16</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>itemType</remote-name>
              <remote-type>129</remote-type>
              <local-name>[itemType]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>itemType</remote-alias>
              <ordinal>17</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>25</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>league</remote-name>
              <remote-type>129</remote-type>
              <local-name>[league]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>league</remote-alias>
              <ordinal>18</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>2</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>levelRequired</remote-name>
              <remote-type>20</remote-type>
              <local-name>[levelRequired]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>levelRequired</remote-alias>
              <ordinal>19</ordinal>
              <family>Data</family>
              <local-type>integer</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>56</approx-count>
              <contains-null>true</contains-null>
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>links</remote-name>
              <remote-type>129</remote-type>
              <local-name>[links]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>links</remote-alias>
              <ordinal>20</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>listingCount</remote-name>
              <remote-type>20</remote-type>
              <local-name>[listingCount]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>listingCount</remote-alias>
              <ordinal>21</ordinal>
              <family>Data</family>
              <local-type>integer</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>759</approx-count>
              <contains-null>true</contains-null>
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>mapTier</remote-name>
              <remote-type>129</remote-type>
              <local-name>[mapTier]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>mapTier</remote-alias>
              <ordinal>22</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>name</remote-name>
              <remote-type>129</remote-type>
              <local-name>[name]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>name</remote-alias>
              <ordinal>23</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>424</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>observations</remote-name>
              <remote-type>129</remote-type>
              <local-name>[observations]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>observations</remote-alias>
              <ordinal>24</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>priceChange7d</remote-name>
              <remote-type>5</remote-type>
              <local-name>[priceChange7d]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>priceChange7d</remote-alias>
              <ordinal>25</ordinal>
              <family>Data</family>
              <local-type>real</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>329</approx-count>
              <contains-null>true</contains-null>
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>primaryCurrency</remote-name>
              <remote-type>129</remote-type>
              <local-name>[primaryCurrency]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>primaryCurrency</remote-alias>
              <ordinal>26</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>primaryValue</remote-name>
              <remote-type>5</remote-type>
              <local-name>[primaryValue]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>primaryValue</remote-alias>
              <ordinal>27</ordinal>
              <family>Data</family>
              <local-type>real</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>246</approx-count>
              <contains-null>true</contains-null>
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>recordType</remote-name>
              <remote-type>129</remote-type>
              <local-name>[recordType]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>recordType</remote-alias>
              <ordinal>28</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>scrapedAt</remote-name>
              <remote-type>129</remote-type>
              <local-name>[scrapedAt]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>scrapedAt</remote-alias>
              <ordinal>29</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>12</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>sourceUrl</remote-name>
              <remote-type>129</remote-type>
              <local-name>[sourceUrl]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>sourceUrl</remote-alias>
              <ordinal>30</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>14</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>variant</remote-name>
              <remote-type>129</remote-type>
              <local-name>[variant]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>variant</remote-alias>
              <ordinal>31</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>volume</remote-name>
              <remote-type>129</remote-type>
              <local-name>[volume]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>volume</remote-alias>
              <ordinal>32</ordinal>
              <family>Data</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>1</approx-count>
              <contains-null>true</contains-null>
              <collation flag='0' name='LRU_RRU' />
              <object-id>[Data_113682F9CEFB4146BB49630360246644]</object-id>
            </metadata-record>
          </metadata-records>
        </connection>
      </extract>
      <layout dim-ordering='alphabetic' measure-ordering='alphabetic' show-structure='true' />
      <style>
        <style-rule element='mark'>
          <encoding attr='color' field='[:Measure Names]' type='palette'>
            <map to='#4e79a7'>
              <bucket>&quot;[federated.16idct418riecw1av8lee103buwh].[sum:chaosValue:qk]&quot;</bucket>
            </map>
            <map to='#59a14f'>
              <bucket>&quot;[federated.16idct418riecw1av8lee103buwh]&quot;</bucket>
            </map>
            <map to='#76b7b2'>
              <bucket>&quot;[federated.16idct418riecw1av8lee103buwh].[__tableau_internal_object_id__].[cnt:Data_113682F9CEFB4146BB49630360246644:qk]&quot;</bucket>
            </map>
            <map to='#e15759'>
              <bucket>&quot;[federated.16idct418riecw1av8lee103buwh].[sum:listingCount:qk]&quot;</bucket>
            </map>
            <map to='#f28e2b'>
              <bucket>&quot;[federated.16idct418riecw1av8lee103buwh].[sum:priceChange7d:qk]&quot;</bucket>
            </map>
          </encoding>
        </style-rule>
      </style>
      <semantic-values>
        <semantic-value key='[Country].[Name]' value='&quot;Russia&quot;' />
      </semantic-values>
      <date-options start-of-week='monday' />
      <object-graph>
        <objects>
          <object caption='Data' id='Data_113682F9CEFB4146BB49630360246644'>
            <properties context=''>
              <relation connection='excel-direct.12hykop101531f16xs61k0pf4jfp' name='Data' table='[Data$]' type='table'>
                <columns gridOrigin='A1:AG901:no:A1:AG901:0' header='yes' outcome='2'>
                  <column datatype='string' name='baseType' ordinal='0' />
                  <column datatype='string' name='bestPairCurrency' ordinal='1' />
                  <column datatype='string' name='bestPairRate' ordinal='2' />
                  <column datatype='string' name='category' ordinal='3' />
                  <column datatype='real' name='chaosValue' ordinal='4' />
                  <column datatype='string' name='corrupted' ordinal='5' />
                  <column datatype='string' name='detailsId' ordinal='6' />
                  <column datatype='real' name='divineValue' ordinal='7' />
                  <column datatype='real' name='exaltedValue' ordinal='8' />
                  <column datatype='string' name='explicitModifiers' ordinal='9' />
                  <column datatype='string' name='game' ordinal='10' />
                  <column datatype='string' name='gemLevel' ordinal='11' />
                  <column datatype='string' name='gemQuality' ordinal='12' />
                  <column datatype='string' name='icon' ordinal='13' />
                  <column datatype='string' name='id' ordinal='14' />
                  <column datatype='string' name='implicitModifiers' ordinal='15' />
                  <column datatype='string' name='itemClass' ordinal='16' />
                  <column datatype='string' name='itemType' ordinal='17' />
                  <column datatype='string' name='league' ordinal='18' />
                  <column datatype='integer' name='levelRequired' ordinal='19' />
                  <column datatype='string' name='links' ordinal='20' />
                  <column datatype='integer' name='listingCount' ordinal='21' />
                  <column datatype='string' name='mapTier' ordinal='22' />
                  <column datatype='string' name='name' ordinal='23' />
                  <column datatype='string' name='observations' ordinal='24' />
                  <column datatype='real' name='priceChange7d' ordinal='25' />
                  <column datatype='string' name='primaryCurrency' ordinal='26' />
                  <column datatype='real' name='primaryValue' ordinal='27' />
                  <column datatype='string' name='recordType' ordinal='28' />
                  <column datatype='string' name='scrapedAt' ordinal='29' />
                  <column datatype='string' name='sourceUrl' ordinal='30' />
                  <column datatype='string' name='variant' ordinal='31' />
                  <column datatype='string' name='volume' ordinal='32' />
                </columns>
              </relation>
            </properties>
            <properties context='extract'>
              <relation name='Extract' table='[Extract].[Extract]' type='table' />
            </properties>
          </object>
        </objects>
      </object-graph>
    </datasource>
  </datasources>
  <worksheets>
    <worksheet name='Sheet 1'>
      <table>
        <view>
          <datasources>
            <datasource caption='Data (dataset_path-of-exile-prices-scraper_2026-12-03_08-11-28-139)' name='federated.16idct418riecw1av8lee103buwh' />
          </datasources>
          <datasource-dependencies datasource='federated.16idct418riecw1av8lee103buwh'>
            <column datatype='real' name='[chaosValue]' role='measure' type='quantitative' />
            <column datatype='string' name='[corrupted]' role='dimension' type='nominal' />
            <column datatype='string' name='[icon]' role='dimension' semantic-role='[URL]' type='nominal' />
            <column datatype='string' name='[name]' role='dimension' type='nominal' />
            <column-instance column='[corrupted]' derivation='None' name='[none:corrupted:nk]' pivot='key' type='nominal' />
            <column-instance column='[icon]' derivation='None' name='[none:icon:nk]' pivot='key' type='nominal' />
            <column-instance column='[name]' derivation='None' name='[none:name:nk]' pivot='key' type='nominal' />
            <column-instance column='[chaosValue]' derivation='Sum' name='[sum:chaosValue:qk]' pivot='key' type='quantitative' />
          </datasource-dependencies>
          <filter class='categorical' column='[federated.16idct418riecw1av8lee103buwh].[none:name:nk]'>
            <groupfilter count='20' end='top' function='end' units='records' user:ui-marker='end' user:ui-top-by-field='true'>
              <groupfilter direction='DESC' expression='SUM([chaosValue])' function='order' user:ui-marker='order'>
                <groupfilter function='level-members' level='[none:name:nk]' user:ui-enumeration='all' user:ui-marker='enumerate' />
              </groupfilter>
            </groupfilter>
          </filter>
          <filter class='quantitative' column='[federated.16idct418riecw1av8lee103buwh].[sum:chaosValue:qk]' included-values='in-range'>
            <min>0.030519999999999999</min>
          </filter>
          <shelf-sorts>
            <shelf-sort-v2 dimension-to-sort='[federated.16idct418riecw1av8lee103buwh].[none:icon:nk]' direction='DESC' measure-to-sort-by='[federated.16idct418riecw1av8lee103buwh].[sum:chaosValue:qk]' shelf='rows' />
          </shelf-sorts>
          <slices>
            <column>[federated.16idct418riecw1av8lee103buwh].[sum:chaosValue:qk]</column>
            <column>[federated.16idct418riecw1av8lee103buwh].[none:name:nk]</column>
          </slices>
          <aggregation value='true' />
        </view>
        <style>
          <style-rule element='axis'>
            <format attr='title' class='0' field='[federated.16idct418riecw1av8lee103buwh].[sum:chaosValue:qk]' scope='cols' value='Цена в хаосах' />
          </style-rule>
        </style>
        <panes>
          <pane id='1' selection-relaxation-option='selection-relaxation-allow'>
            <view>
              <breakdown value='auto' />
            </view>
            <mark class='Automatic' />
          </pane>
        </panes>
        <rows>([federated.16idct418riecw1av8lee103buwh].[none:corrupted:nk] / ([federated.16idct418riecw1av8lee103buwh].[none:icon:nk] / [federated.16idct418riecw1av8lee103buwh].[none:name:nk]))</rows>
        <cols>[federated.16idct418riecw1av8lee103buwh].[sum:chaosValue:qk]</cols>
      </table>
      <simple-id uuid='{BAB5B086-134A-4114-A57F-95B78DE008B8}' />
    </worksheet>
    <worksheet name='Sheet 2'>
      <table>
        <view>
          <datasources>
            <datasource caption='Data (dataset_path-of-exile-prices-scraper_2026-12-03_08-11-28-139)' name='federated.16idct418riecw1av8lee103buwh' />
          </datasources>
          <datasource-dependencies datasource='federated.16idct418riecw1av8lee103buwh'>
            <column datatype='string' name='[icon]' role='dimension' semantic-role='[URL]' type='nominal' />
            <column datatype='integer' name='[listingCount]' role='measure' type='quantitative' />
            <column datatype='string' name='[name]' role='dimension' type='nominal' />
            <column-instance column='[icon]' derivation='None' name='[none:icon:nk]' pivot='key' type='nominal' />
            <column-instance column='[name]' derivation='None' name='[none:name:nk]' pivot='key' type='nominal' />
            <column-instance column='[listingCount]' derivation='Sum' name='[sum:listingCount:qk]' pivot='key' type='quantitative' />
          </datasource-dependencies>
          <filter class='categorical' column='[federated.16idct418riecw1av8lee103buwh].[none:name:nk]'>
            <groupfilter count='20' end='top' function='end' units='records' user:ui-marker='end' user:ui-top-by-field='true'>
              <groupfilter direction='DESC' expression='SUM([listingCount])' function='order' user:ui-marker='order'>
                <groupfilter function='union' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate'>
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Atziri&apos;s Contempt&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Atziri&apos;s Splendour&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Atziri&apos;s Step&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Beacon of Azis&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Birthright Buckle&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Black Sun Crest&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Briskwrap&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Clear Skies&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Daevata&apos;s Wind&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Darkness Enthroned&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Double Vision&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Duality&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Dusk Vigil&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Eventide Petals&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Evergrasping Ring&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Fairgraves&apos; Curse&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Fixation of Yix&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Forgotten Warden&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;From Nothing&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Geofri&apos;s Sanctuary&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Grip of Kulemak&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Heart of the Well&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Heroic Tragedy&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Igniferis&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Ingenuity&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Ligurium Talisman&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Lochtonial Caress&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Loreweave&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Mastered Domain&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Megalomaniac&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Midnight Braid&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Necromantle&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Nightscale&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Prism of Belief&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Sadist&apos;s Mercy&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Season of the Hunt&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Sire of Shards&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Tangletongue&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;The Everlasting Gaze&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;The Unborn Lich&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Tyranny&apos;s Grip&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Umbilicus Immortalis&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Ventor&apos;s Gamble&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Waveshaper&quot;' />
                  <groupfilter function='member' level='[none:name:nk]' member='&quot;Wraeclast Besieged&quot;' />
                </groupfilter>
              </groupfilter>
            </groupfilter>
          </filter>
          <filter class='quantitative' column='[federated.16idct418riecw1av8lee103buwh].[sum:listingCount:qk]' included-values='in-range'>
            <min>15000</min>
            <max>22965</max>
          </filter>
          <shelf-sorts>
            <shelf-sort-v2 dimension-to-sort='[federated.16idct418riecw1av8lee103buwh].[none:icon:nk]' direction='DESC' measure-to-sort-by='[federated.16idct418riecw1av8lee103buwh].[sum:listingCount:qk]' shelf='rows' />
          </shelf-sorts>
          <slices>
            <column>[federated.16idct418riecw1av8lee103buwh].[sum:listingCount:qk]</column>
            <column>[federated.16idct418riecw1av8lee103buwh].[none:name:nk]</column>
          </slices>
          <aggregation value='true' />
        </view>
        <style>
          <style-rule element='axis'>
            <format attr='title' class='0' field='[federated.16idct418riecw1av8lee103buwh].[sum:listingCount:qk]' scope='cols' value='Выставлено на продажу' />
          </style-rule>
        </style>
        <panes>
          <pane selection-relaxation-option='selection-relaxation-allow'>
            <view>
              <breakdown value='auto' />
            </view>
            <mark class='Automatic' />
          </pane>
        </panes>
        <rows>([federated.16idct418riecw1av8lee103buwh].[none:icon:nk] / [federated.16idct418riecw1av8lee103buwh].[none:name:nk])</rows>
        <cols>[federated.16idct418riecw1av8lee103buwh].[sum:listingCount:qk]</cols>
      </table>
      <simple-id uuid='{B7AFD46B-47A5-4CF3-B120-13F71A7ED38D}' />
    </worksheet>
    <worksheet name='Sheet 3'>
      <table>
        <view>
          <datasources>
            <datasource caption='Data (dataset_path-of-exile-prices-scraper_2026-12-03_08-11-28-139)' name='federated.16idct418riecw1av8lee103buwh' />
          </datasources>
          <datasource-dependencies datasource='federated.16idct418riecw1av8lee103buwh'>
            <column datatype='real' name='[chaosValue]' role='measure' type='quantitative' />
            <column datatype='string' name='[icon]' role='dimension' semantic-role='[URL]' type='nominal' />
            <column datatype='string' name='[name]' role='dimension' type='nominal' />
            <column-instance column='[icon]' derivation='None' name='[none:icon:nk]' pivot='key' type='nominal' />
            <column-instance column='[name]' derivation='None' name='[none:name:nk]' pivot='key' type='nominal' />
            <column-instance column='[priceChange7d]' derivation='None' name='[none:priceChange7d:qk]' pivot='key' type='quantitative' />
            <column datatype='real' name='[priceChange7d]' role='measure' type='quantitative' />
            <column-instance column='[priceChange7d]' derivation='Sum' name='[sum:priceChange7d:ok]' pivot='key' type='ordinal' />
          </datasource-dependencies>
          <filter class='categorical' column='[federated.16idct418riecw1av8lee103buwh].[none:name:nk]'>
            <groupfilter count='20' end='top' function='end' units='records' user:ui-marker='end' user:ui-top-by-field='true'>
              <groupfilter direction='DESC' expression='SUM([chaosValue])' function='order' user:ui-marker='order'>
                <groupfilter function='level-members' level='[none:name:nk]' user:ui-enumeration='all' user:ui-marker='enumerate' />
              </groupfilter>
            </groupfilter>
          </filter>
          <shelf-sorts>
            <shelf-sort-v2 dimension-to-sort='[federated.16idct418riecw1av8lee103buwh].[none:icon:nk]' direction='DESC' measure-to-sort-by='[federated.16idct418riecw1av8lee103buwh].[sum:priceChange7d:ok]' shelf='rows' />
          </shelf-sorts>
          <slices>
            <column>[federated.16idct418riecw1av8lee103buwh].[none:name:nk]</column>
          </slices>
          <aggregation value='true' />
        </view>
        <style>
          <style-rule element='axis'>
            <format attr='title' class='0' field='[federated.16idct418riecw1av8lee103buwh].[none:priceChange7d:qk]' scope='cols' value='Динамика изменения цен за 7 дней' />
          </style-rule>
        </style>
        <panes>
          <pane id='1' selection-relaxation-option='selection-relaxation-allow'>
            <view>
              <breakdown value='auto' />
            </view>
            <mark class='Bar' />
            <encodings>
              <color column='[federated.16idct418riecw1av8lee103buwh].[sum:priceChange7d:ok]' />
            </encodings>
            <style>
              <style-rule element='mark'>
                <format attr='mark-color' value='#4e79a7' />
              </style-rule>
            </style>
          </pane>
        </panes>
        <rows>([federated.16idct418riecw1av8lee103buwh].[none:icon:nk] / [federated.16idct418riecw1av8lee103buwh].[none:name:nk])</rows>
        <cols>[federated.16idct418riecw1av8lee103buwh].[none:priceChange7d:qk]</cols>
      </table>
      <simple-id uuid='{CF018AA8-940D-4B8B-98F6-CEFECB1CFD13}' />
    </worksheet>
  </worksheets>
  <windows source-height='30'>
    <window class='worksheet' name='Sheet 1'>
      <cards>
        <edge name='left'>
          <strip size='160'>
            <card type='pages' />
            <card type='filters' />
            <card type='marks' />
          </strip>
        </edge>
        <edge name='top'>
          <strip size='2147483647'>
            <card type='columns' />
          </strip>
          <strip size='2147483647'>
            <card type='rows' />
          </strip>
          <strip size='31'>
            <card type='title' />
          </strip>
        </edge>
        <edge name='right'>
          <strip size='160'>
            <card param='[federated.16idct418riecw1av8lee103buwh].[sum:chaosValue:qk]' show-domain='false' show-null-ctrls='false' type='filter' />
          </strip>
        </edge>
      </cards>
      <viewpoint>
        <highlight>
          <color-one-way>
            <field>[federated.16idct418riecw1av8lee103buwh].[:Measure Names]</field>
            <field>[federated.16idct418riecw1av8lee103buwh].[none:corrupted:nk]</field>
            <field>[federated.16idct418riecw1av8lee103buwh].[none:icon:nk]</field>
            <field>[federated.16idct418riecw1av8lee103buwh].[none:itemClass:nk]</field>
            <field>[federated.16idct418riecw1av8lee103buwh].[none:league:nk]</field>
            <field>[federated.16idct418riecw1av8lee103buwh].[none:name:nk]</field>
            <field>[federated.16idct418riecw1av8lee103buwh].[sum:priceChange7d:qk]</field>
          </color-one-way>
        </highlight>
      </viewpoint>
      <simple-id uuid='{FB92998D-CAF9-4FA6-810B-885803EAA0E4}' />
    </window>
    <window class='worksheet' name='Sheet 2'>
      <cards>
        <edge name='left'>
          <strip size='160'>
            <card type='pages' />
            <card type='filters' />
            <card type='marks' />
          </strip>
        </edge>
        <edge name='top'>
          <strip size='2147483647'>
            <card type='columns' />
          </strip>
          <strip size='2147483647'>
            <card type='rows' />
          </strip>
          <strip size='31'>
            <card type='title' />
          </strip>
        </edge>
      </cards>
      <viewpoint>
        <highlight>
          <color-one-way>
            <field>[federated.16idct418riecw1av8lee103buwh].[none:name:nk]</field>
          </color-one-way>
        </highlight>
      </viewpoint>
      <simple-id uuid='{9212FF97-DC05-4ECB-8B7F-10EF19E00B20}' />
    </window>
    <window class='worksheet' maximized='true' name='Sheet 3'>
      <cards>
        <edge name='left'>
          <strip size='160'>
            <card type='pages' />
            <card type='filters' />
            <card type='marks' />
          </strip>
        </edge>
        <edge name='top'>
          <strip size='2147483647'>
            <card type='columns' />
          </strip>
          <strip size='2147483647'>
            <card type='rows' />
          </strip>
          <strip size='31'>
            <card type='title' />
          </strip>
        </edge>
        <edge name='right'>
          <strip size='160'>
            <card pane-specification-id='1' param='[federated.16idct418riecw1av8lee103buwh].[sum:priceChange7d:ok]' type='color' />
          </strip>
        </edge>
      </cards>
      <viewpoint>
        <highlight>
          <color-one-way>
            <field>[federated.16idct418riecw1av8lee103buwh].[:Measure Names]</field>
            <field>[federated.16idct418riecw1av8lee103buwh].[none:name:nk]</field>
            <field>[federated.16idct418riecw1av8lee103buwh].[none:priceChange7d:qk]</field>
            <field>[federated.16idct418riecw1av8lee103buwh].[sum:priceChange7d:ok]</field>
          </color-one-way>
        </highlight>
      </viewpoint>
      <simple-id uuid='{AE5E2841-3FD5-491B-AF78-82FDCEB0E8FD}' />
    </window>
  </windows>
  <thumbnails>
    <thumbnail height='192' name='Sheet 1' width='192'>
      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
    </thumbnail>
    <thumbnail height='192' name='Sheet 2' width='192'>
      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
    </thumbnail>
    <thumbnail height='192' name='Sheet 3' width='192'>
      iVBORw0KGgoAAAANSUhEUgAAAMAAAADACAYAAABS3GwHAAAACXBIWXMAAA7DAAAOwwHHb6hk
      AAAgAElEQVR4nOy9eZhsd3mY+Z791L52V/W+3kVXEkjoSojFGGRsIwzGHuNx7NiJtziZ5Bmc
      MZMJzhAPT2wm9oQ4xnaesZPBPF4wxhgwj5d4A7EJENqu7t63967uqq59rzr7mT/66kpCEgjQ
      7dOo6/2ruvosX52q77d8q+D7vs+IEccUMWgBRowIkpECjDjWjBRgxA2azWbQIhw6IwUYcQPH
      cYIW4dAZKcCIY81IAUYca0YKMOJYM1KAEceakQKMONaMFGDEsUZ++h/NZjMQU1in3ebiI59F
      lDXufu0bkSTp0GUYAd1uFwDP8xDFmzM2HrVrP0MBUqnUiyrQC8G2LN7/3vfwhb/7M3LzC8RS
      cV73hrfctIc04mszNjaGZVmoqnpTrv9c1251Df70M5e+5Wt7rocofQsKEATtRp2NJx7mzlsW
      kcMh/uD/fT/LJ1/O9MxcYDI5Zp/CbgnXh9T4GJoYIhp99g+i26xQaZtMTU6iqy901vJpVUv0
      XJWJXBZJeHFl/3akN7T4qy+tBnLvwIdZSVFwJZVBp0Vhu4woxvA9L2CZdBIJkf5AQRV6bK3v
      Uq61cG2TSrlMf2gBUK9WSaWTXLlwkf5wQLPZZDjs02g06BsWg26bZrONbZs0m83r5/lUKi0i
      mssT5y5jWQalUpHOwGTQabG/X6JaqVKut3Asg/LT7jfixSdwBRAEWD55miuFAWvbde48exe2
      MQhWJlFC1zVUTUeWBDxfoLZXYGP9MvVOlwuXr+FzMFNsb2zgqWFKq5cptQa41pDC9jUee2KF
      Kxcv0OoZtKoFrm0WcTwXAFGSiaVyJHWLK1fXkLQQa6urFLc28SSH7UKN4t4uu+uXaXS7XLgS
      zOh4HAhcARKpDPlMBtEaolpDksks8yduCVqspxBEEqk0EU3FlxRUNcTi/DQAoqSSyeXRvCGu
      HGVxforSToGxmTkUfJZP34JRXsUITTCfj7K6UQDANgdUyvv0XZWQIiCJApIkIqshEskEyWSC
      kKogijKqGr5xvxEvPoHvAQDEeApL0Bl6Bp1u90hsgLVQlrkZAVWFXE4EbwZJFqhU6kiyjACM
      T05RbfWZmF8iogioAswuLlLvDjlxch7XNUjNnCKh+XRMjRML44DAxFSedt9m+dQpNCwq1Sbz
      C0togosiqUxNavh+ElWGcrWJPLKK3TSEo5ARVqtWMYwhjzz0EHMLC9x519mgRTqWVKvVQKxA
      3YHJA49vfcvXdl33GzahP0MBgvIDPB3bthAAWbk5X8CI56fb7RKLxb6pH9IL5ahdO3A/AByM
      Cp12E0mSqVcrxGJRUmNjB0sNIfjl0HEiiBkgyGsHvge4fPE87/9Pv4TndtBCCfBclk/dwlve
      9mMsnrgNISA7+XA4JKTLdPsOsWgIALvfxZA0YvrzP+R2p0MiHn/W+2avgaOmiVw/1fds9nYK
      WB7E0uOMJaPPL4w9pG1LJMKjWfHFJlAFqJRLvPNf/iihsIDhhJmezTLsNQGJ+aVbEcXgNn+F
      7W100UXPLeC3W3iCjNjep6qNIVhDbE8gHtFodbp4vkQ6HaPX7rJR2OXW0ycYDoYoqnYwKukR
      9gslxpeitFoDVD1MSJPJJFXObQyYmtZo16tYgkI6qmGh4TsGmiLR6Q8IeX3WKy7TmSiZbBop
      qFHhJUigCvDFzz+Ai8/E9EkUPcnSyZfTbmwhSCqiGOyX3Cht4ifneWVUZXN1nY2NCrfdPgv4
      NKv7bG1sMHPiNhq2T8RqYXVC9NQUvudT3lmhYcWYz8fY2dqi5YW592Un6NUKrO4bnD65SFhX
      CYVCqKqHMGiy0xgQdnvYdZt65DTW/gq5uIoXy6NJHpbt0G2WUMMJkpHAJ+6XDIEusG+57Q7e
      95t/gCeEiSfH0XWdUrGE73uBr/1T+TmmIh6F/V16ls5YVMcBXMug3jOZHItgOiKpdIZIWMO2
      HFRNQRBFRDXC4vwsjUqRVG4KWfRQVZVY+sAfsLZVeObNfA9JlpFlBUGWsPtdBoZ1ENsiioii
      SDKdIRIOEbzN7qVFoEPJqdNn6Pd7vOn+70OSFQo725RLe/zsP//fghQLgJnZOUIhhXbHQBM6
      eJll0pkYniDTl31sL0symUFQZMTwDKIsUy1XyOcnScd1JEUiPz1Hsz3gxOI8AL7n4gkqi3Nj
      BzdR4pxciKBGNHJ2GYcs2UwUv1TBmV9gKhujVKljJ5LMRHQUNAR55BN4MQncD+D7PitXL/Hx
      j/4hjUaFN9x3P/e/5e1Hwhl23AjKDxDktY9EPoCm69xy4lYETjI7u0S9Xj90GUY8lQ9w1Gz1
      N/PagfsBbMfhHz7153z+zz7EVrGKqqh84ON/TyabPXRZRhw/P0Dg64xLV6/yWx/4Ey6UXM5v
      N/nME9d47PHHghaL4XAYtAgjDoHA7WnZRISsbFIcDLCNAa+8/RRzM8FHPxZ2djh56hSONaTe
      7BJPphBcG8PxCMk+nYFFPBZFkCRsY4geCuM4DuaghyvqxMMyvcEQRQsj4KOrCpZtX/+/RjIe
      DczJN+IpAlcASRCZXHgZ5eLnSSYT3P7ys+iaHrRYPGkb2Fi9Rio3ycrqCna7zfj8IuvFArGo
      SnVfxtNTtItrLJ2YoVEz6bouotVnaXmZ3Z1tGgOfyaROLhenWB7QMW0ku8/J288SD40sOkET
      +BJoLD+FYw+wHRtR9sjkJ5ldWAxaLKxhn2arg+OLaLqGLAjEMnlm8xkkWSGWzDG9sIRVX2Nq
      apqVq2Vy+TiqrjM1O0+ntEt8cg5Ncskkwly4VmY6F0PVNSZn5wkpo+H/KBD4DOD5HrIwxHEM
      7GGfaqUStEgAjGVTNNodFhfmqDU6zC4uI3kugqSwvDBDvT0gJiksLd2CnsoSiSfIZNO49h6m
      65Obm6PaGrC4dIJ0MsSymiSWTjBl7mG4PkLAnu4RBwSuAKIgcmp5merGGgMjxtKJk0GLBEB+
      5qlZaDryzOC2aDJLNHn9D30cgLGxA6vV+OTMjeNmbxwE+TH9Wf8fETxHJh9gOOgjywpGu0E0
      M45jWyhHYC9wnBjlAwSUDwCwfaFAu1Zld+Uighbm5Ktex+T0aLQ8bI6bHyDQJVCv3aBW3kKU
      I1iuxWf//PdoVYtEkyd5zQ//eJCiUd/fxZGjjGUSiM+yV7p0uwaxWOQZ73q2ielLhFQZ8Oh2
      B8RiT8X5e65FuVQmms6hOH38SIonDUGe2WUgxHiO8kMjbiKBWoGazTof+/3f5dMf/2Me/tzf
      oWdDDK0m8dlpttdXA03P3K/UUJwGl1ZLGIM+nU4X0+zy+GMX6RsDtta3qNYa2I5Nq1Gj3uri
      uxamZXLhsXM0e322N7ep1aqYjofvuVy5dBk9nsQcDmjtbtC0PNqNGs12D7u1y9peg3ZviGub
      1Go1TNsN7PMfFwKdAWbmT/CP/vm/48F/+BtapU3axTZy8nYcV2B6bhFZDk48c9ClUodoMkmr
      us/2zibxmVsYDgbYjotpDOlXKwz9AfVCh4Q6YJBI0faiDAcDTMvGNg0cu8dOwWdxKg5qCNHq
      st9ySAGD+j4tw0Y098iEBBzPZe3qVaKahxCOs1lscPfLjoZR4KVKoDOA67r4jkutVEVVoly6
      tEssm+dH3vELaOFwkKKhR+NIno8kOuy3+kxOZkFQiMdjhFSFWDJDOhbFF0AP6SjXs9cEUSGZ
      TBAJ64RiCTLpNKLvIsoSnmmAFsExDQB810MN6Wiaig/ooRCKepAHrYdjLMzkA3wCx4NAZwDb
      tnnvL7yTwpce5D0f+ziNVp2z3/EdRGLPzqk9bGbnl4hGQtQbbcL5LEPLZTqbYqgY9IY+U9M5
      dFlEcLpU2hViC7NMpsIkXQU/YtPpGExPTyApKhN5HUFUOLE0R6naYCw3TkrPkQzFaJdLeLEx
      0gmNXqlKdGaBpOZRLNch9DXyhEe8KASqAJIk8brvfyuV+TlO3nYb2fEMX/ybT8L9QUp1QDR6
      8OPLZNLPeD8Wmn3G3xFP5vY7EujXE+VjAKEcT1fhJyczPZpk4Wm+AQB9curG68WF2I3X8wvB
      DwLHgUD9AL7v410vhCsIAoLvgyjiex6CKCKMosUOlZEfIAA/gO/7FB97nMTMNKW1LZZffQ/n
      PvFJxk+fYurMEaoRekw4bn6AwIPhho0Wj/zNp3jkM1/koc9+nuJukfOXLvLRD/4BQWZruo5J
      qVj8pkyR/V4Xy7LpXM+wejr2oIvhgu85NFsdAKxhl+7A/JZlfjrOoMvwa4juOwYDK9gy9EeB
      QPcAvu/TKBbZXe9jXlMoFXX+4z/8Cra7yuK9rw1QMpcr5y8xubSIZdmYvRaeHCKqSwz6AzxJ
      g+Y6RXGO5TEN23FQVJVeu4UWibNf2iGRmqZY3uP00hzdgU0yGccyhrR2NmDu5WSlPo8/9Bj3
      3vedlC8/zF74Fu6ej9EbOsSiPpcvVzl1eg7ftfGQCGsi7e4ABAHP9Ugkkwy7TRxRJx7WsEwD
      RBnb7OOKIZTmLrtanomIRlSXaLa6xJIpcAxsD8KSi+nKCPbg4PqRUIDPOzgCVYDW1jZ//aGP
      0N4J891nX87pH13kHT/3cVLZNm8+e2dwgjltXG2cdCKJ0drlWsVHHWwixZO4goLd6ZAO9en6
      fZrDDdaGYaZ1Gyc6RnN7hWT8yXWox8UnzhOLqOx3xrCbXZKSjQaAQCoept5sYQoKIdHh4oWL
      xKIy+0qSXreHaZnUS7sUivvcujjOupHFq60ymc3TH1aotXWi1gb1zBi1/Sbz42kqloliDkio
      EgPPZKO8S1zxiWRzXLq6gtupMT53AlVps2mMMdy5ytzSSfRjqgCBLoE8WaLea3Ox9znK5b/l
      L9/3W7jxIY/uFbn2+GOY5ou7LHjBSFE8o0av38e0TDQ9QkRXcVEYHx8nqivEkikS8TiKrLF0
      4gSaAOFYFE15+iP1ESWFxNgkubiCqsUIaU+tUeNj49Q3LhJOTeEDoqyQyEwzM5kmkUigOj26
      vk46Ecb1IDuWJ5MdI5uI4XsWih4lel2uheVlYiGNSDSKqkj4SIzn8oR0Gc8XCUdjKCKcPHMr
      vWaJ7sACQePMmVO09rfoH9MmNIHOAKmpKSaWFjm/epnfXv8jLmxs0hz0WExncWXxpm2Wvi6C
      yunlaXaLRbL5aRJODTc1yUIijKCo6FNTKLqMtlNBHZ8irAqoi8uU9krkpueIqKCoOqo2j2gP
      KDf7jE9MkY7vY9hJcipIQoj8xASpRJR4KkbcAMFUqLUHRBJZxtMdhmKEsbCDE54mmY0Tk8FX
      p9BlhXExjV4rY4UnWUjH8AUZp9mlVa8ykZtlPCpja5CYmkYVfSrVKjNzixjtGon0BLF0lCVP
      ptc0SOVniSgQ0HATKIHXBdorFPjERz5Kp9umOzS4+vDD3PP6+/iFd/0bNE0LUrRvO1zLwhEE
      NEX5ps4/jnWBAs8H8DwP3/cR8Fm/8jjtvsWdZ+/F92xEUUEcdUc5NEZ+gEPwA/ieR7e+w2f/
      4sOkl85SvvJZ1lfXeduP/RP+8oPv5VMPrfKeX/4P9AqPsN7RufeVr2P59nuYmp4bOcYOgeM2
      Axz6HqBcuMIf/5d/x9//7WcJpVJMpOOsbexy/vxX6A1MqpUmVx77FAsZkWtfeZDNz3+CYXKe
      3/i9vyCdTH/9G7xImIaBpusHfQJCz28hMXs9PFlGkGX0AKNXR3xzHKoVyPd9PvrHf8SHPvEA
      c8tL3DKX5tMPrTC9MEGj1uLxlQp6NEx3v8ATT1zl3EaFh/ddvvD4VT79wKcPU1R2dnYAWLl2
      FdexaDSa2K6HORzQ6w/wPB9j0Ke0vkGtVqVYq9DqDLBNExcwTRPLHNJqNhiaJhcvXqDXH2Jb
      Bo1GE8f1MI0BQ+OYml+OCIc6ZJmDNpcf+iJTi7chen3OX94hHtOYSHiYZhR7u4/tily8tsup
      xQSZdBwvMkv5ykVOLJ84TFFpVYus+D71zpD1S+cRwlG291uM6SYbGyXmb1uiUTbQTZsIHp2u
      ybBcQ7QcJu5+BZuXLhJXfITUBL1imV67Tbc3ZL2wQjQaplDL0C1eZfn2ewh9jY4zI24uh6oA
      ihbmu3/4p3noK48Qdip84cI2WiLP5YJBs91FkQQ63T6bZQcbl0LZ4g//9H2kkymmDrlaXDyT
      59SpU/QHj+AjEomnSKuwszkgn4pj2gP0aIawYAIS4/k0TnmPgeNiGgaO66PEo2THsuwYJqlU
      ilQyRmVPIpbOk5B0mtIC+cwo6jNIpPe85z3vOaybiaLELS+7g/u+53sxHJdoepzf/J3fo7C9
      w5cfeRTJ9zk5M0YmG0MLa6Rn70QLhXj9699w6NXiNE1D0zRCoRDZbIpGo4UeSRFWXFBC5Cdm
      8Ac1HCXM2HiWkKYR1kMkMjEa5TqJ7BjZdBpV0wjpOomQTLVjMJVLUm10icSTJOPR4Hwdz8Fg
      MCASiRw5S83NvHZgfgDf928IXK9V+ehH/piLTzzG6177aorbK1ze2OKeV34X97/1bUxNTY8s
      QIfAyA8QUF0g3/fpd1o06jUi8QSRaAwBAcsYHgRwjTgURn6AAPIBysUCD3/2f/CZB/6KsakT
      dFot3vDmt3Pfd33PqEtMALwUZgDrsT/Ad15YYEeghut+r8eXPv9p/vvv/Dpj4wLbexdod2Os
      75WJxqKcPXtvQJUhPIZDi1BIxzTNZ4dkOAZ9VyaiHcjmORaWL6ErzzP6uDamJ6JJPkPLJ6R/
      c6EKI14Y5kO/C0b7BR0b6BBbqZT5kw99kP6wQrvd5dpOjXK9zbkLl1hbXwtQMptrK5sA7Oxs
      Y5sG7VYLw3ZwbJNBvcB2tY/tuHiujW2ZmLaLMRzQajZxPB/TGNAfDPE8HwY1tmsDcNqsbJax
      LZN+f4Dj2Fy6eIGhYWEOurS6/UCTgI4jgc4A1VqFWqvD1r7DudUSmhIiFDGYnZ1lcmIqwI2v
      j+ceZEt5nsfWynnkZJ5euQb9FuMpDVcwWF2rkRCHCCGNppdgsL9FfiJKtdyi41hoosnM9CkS
      gkepsIHfsOjbWVrVIoW9HaT4Mt16ne54lfXNChHFIb98O+PxUU3UwyLQGWB8PA+SiqzEmZle
      RItEUDWVpaVl5uYWAlQABVF0MM0BpumjhuLkc2MoMghymGQsgqyGCUlDigORjH7wGGOpLGPj
      GQTTRAvH0JSnxpfc9AKnlhfQZSjXu0xM58ARSGcypCIKkhoiPzlLVB+FUxwmgT7tyclJTt9y
      BklVuLaxQSKR4Owr7uadv/AuFhYWA9wES8xPj1EoFJldWkLxDFRZZTI3gdNvstcakpvQwFFx
      Y+PIcZnpsIzghVEUmYmFKKXSFvuNLvlJEdQ0k7IMssbiTAh3oNAxLGZnUjh9m+pQZT4Xot0b
      EM+MmgMeJoHmA/i+z0c+8vt86oF/IBFP8d1vfDN33PEKUqkUiqIcadu/73u0mi3iyRTSVze7
      8FyazSaepJJKxJ6juO7R5KXiBzC/9F/xHeMFnRO4H6Db7bC1vUU6mcIyBqQzWRKpzKHKMOKA
      kR/gJvsB+r0ef/bh36fd6RNLpBkOB2yur7JX2MZ1DMbTMX7kx3+apROnbpzjeR67u9tMTc0G
      Wiz3uPBSmAG+EQ71F3X+kc/zgd/+Vc5dq3ByTCObTtAxJcKZMWLxCL6oUCxs8Pjjj1ArlxEl
      mS9+8UFsc8CP/8RPcOrMHYcma6fdJppIgGvT7Vsk4pGvebxn9THFCCH5ercbNYQiP/8eZtDv
      E4587WuOuPkcqgLcdsdZTs/m2NxsossgYrO/U0YutVi68w4imWkeurjKBz/8ESRfZOnkGVzH
      YyybptftHKROHtJ6+sojn2funjcR6lzj82sO97/mDKbloOk6vmthOR6aqmEbfWxBQe7ssOlM
      sTAWori3RTq3jCYYeJJORFfodtoo4Ri6LGCYFlvbO5wZVb4LnENVgEg8zeLyLVh/f5Hp7BhD
      28V2fRTPJqyFqJerPPLQ55AkmJ+bBdvk59/5iyyfOHHoG+JoNkenUqI9tBlPqHTq++zsbOFE
      55HNGqm0htHTqA/6qBhMpzV6do+LpXWSSRW7V2Kr4aGZdZR0EoQw/c1tIrqEHM9iWKPmF0eB
      Q7UziqLEXa9/M3e+bAlF1PC0JKFYkvHJOaZn5yntV2i1BnTqXcLRMU7f+Xo2167gee6he0hl
      NYI43MfR0khAqdpgaiqHbRhIaohYNITvmCihKFMz84Q0mXRmjLAm4wOeYxKKZ0lFNXqmSyqV
      JqrJdG2BifEsIXWU7H8UOHQzaK/d5EsP/DWrVy9jEOL+7/9BImqUzUKVtmdT3FynUdznp372
      HzOeG+Nv/+oTdFp1fvBHfhLtEHMCOu02omvhh+PYQwPB6tLoG0QSOdxuif1alczUy1GsfXq2
      zGwuztZehUR2kpjmo2phavu72GKI2VyCnb0SajhFJuyzXWwQjieZzh8tm/9LxQz6jXDoCuD7
      Po5js7W2SqW8zz2veR2KotxY33ueh+f5yLJ04/jC9iaW0WPp5G0IQUeI+j6ddgPDhnQmjfwS
      anh97BXgsP0AlmmiqCqCIODYFq7rounHs0blUWDkBwiwT/Da5XMMh0Nue8W9R9oD/FLnuM0A
      R8azdOHcoxiWyZmX340UsMPLtU0azRaeD5F4DFlQ0Z8jSM3od+ibPslk/NnhEC8SvmvRN32i
      IZVef4CMjxQJ4VoeujbKK/hWOTIpV7fe8UpOnrnzyJRCNIc1tneamGaD3Z0q3YGB73t02i2c
      66HS+7vb9Ic9Lly8gu16dNttLMfFdWwMw8RzXYb9Ln3Dvn5uG9v1cB0H07JwHZuhYeC6LitX
      r2CYNo41pNMd3LB61bfXOLe6hee7rKyvU165Rtd3GZrXzx8aeJ6HZZp0ul0838c2DSzbwTYH
      dHpDRhkGz8+RmQE2N1ZpNhq84u57gxYFSdFIZ5J0DZmw4rBWb9Dt7JNMyBjo9DZKnL3zFgRJ
      YSw/hTvsULh6kZ4cpt/dIuL1CWUmSSoCu0MDcTAgqskYSojeRoGQ1UZITZOPwV5xD1+boFsr
      EU0l2dvcI6oLJOZOM5UKUep7zIR82oOn7c2cHhs7HWZTPnulAlJkinazSyYtko7E2Gk6zE2m
      2V67RkT2iJ96FdOxIzPWHSmOzFMplfbZLuwevYwoUSI/OU0qGmbouERjSeZnJw7+53s4tslw
      aOO7LpFkisW5aRZP3YJsN2n0YCw3TjSs0BvYJFIpFmYmCMez3HJihnqtQ25iAnyPsfEc+XQY
      UQ4xPjFDIqTi9hu0uwPanQ779a9K8fM9qo0uEzM57N6QbH6CdCqB1+8QyUySToQRJZXc3CKJ
      0UrpeQm8PPqTFLY3aTYavOzOu4IWBQDHHtAfCEQiYBgSuEMUVWBza49IapyZfIZ6cZPtSof5
      pVMkdJ+1tQ20WBbNHzK0PGKKyHq9weTEHFNpjdW1bcLJHMmISjQRo7G/S7NrkMzkEYwGfSFC
      2OtR61jMLC6iuCaupBJWBZrNAR4umu+hJKP0OjbesEFraJJKZFE0HVV2EUWN/cI6QjiL7nWp
      dU3ml08TfgFKcOzNoEHy/v/nV+gNB7zr3b9808xkh409HOLIMqFvsl7/YXPsFSCoukAArutQ
      KRVwXY9oLEYiNTYyhx4yIz9AAH4A13Xodepsb63wN5/4/+gbFrncHD/0T/414xNTX/8CI15U
      jtsMEKgVyPM8/uiDv8PEeJJrFx9GlRUur62g6Ukunn+EXIAK0GnV8USdRCyMbVkomsbXm4+s
      YY+u4ZFJxel1mti+TCIe/bZJiTyOBGoFunr5EhPTi3R7XertAZuXv8KZ2++gVGnxxPnLgVqE
      tjc3GbT2WNmqYgwNeo1ttoodXM+j1+1gOwe+AN9z6LQP3i9sXKNvH7y/vbWJ2atxeXUXx7Yw
      LRvf97FME8f1cB37We/5vod5/bXn2nQ6vaNnFXuJEegMsLp6jVe+6l4e/kKFi498DtvTCHX6
      /OhP/Axf+sq5Q02A+Wo8z8NxXEQJdtY3iScdCnWDkOOz15Mwehu8+p47uHbpPOFUmo3dMna9
      STx+0PDCti1s10PwPXa3Nyju7JBbPEWl0WZhbpa9a+dJTC4wlY6ytlWg1rVZSCv44STNTh9p
      2CYc0dlPzHFyalQf9WYR6AwwMTnJb//qv+WP/vtvUCw3cByDV33Hfdx17+vRrgfJBYUgCjRq
      bRLJg7TFRDrL1PQMkmURTqRZnJ8BwBIUpiYnkX2P3OQUMxPjAIiiiBpKcmJ+nJ5hk09r+JE8
      y5MZKpUaJ2+5FaffobRdQM9OoAg2jicyPpZFFn1cQSaTm2Q8PgoOvJkEagZ1HIe33ncn5dIu
      Z249zRvu+05uv/tNXLi0wn33fRcLi8tBiUa71SKRiFEqVdFUhVgyzPrVTaaW5ihtbiJG0izP
      TWK0q2ztt8hNz6G4A/RoElmEVqtFMpnE91wKW+sYtkN6bIJWvU4okcbvNzBQmMhE2SnWUUIR
      clGRa5t7SJEUCxmNQrXD5NwS6ejhtIs99mbQw8b3ff7T//1LfPC//SYT+TQnlqY4fddbePP3
      vY2Tp04fOzOo0WvT7A2JJzNEAiige+wVIAg/gG3bnHvsUdrtBmfPnh3Z/wPkOPoBjown2Pd9
      WvUKycz4SAEC4jjOAEcmGM4Y9Nm9vHIkzH7OsMuVy0/w+OPn2W9UqNcHz3mcOWhz+cIFtotV
      vK8Su7O/z9PPMjpNhl+jEITvOpQr1W9d+BHfEEcmHHr94gXWNlY585rXBC0Kkh5lZirNdlEi
      ptqce+QKqeksy/kEO/s1oqkx8pk4hc1tpk+eoba5QjOq0CvXUFNjWJ0qzb0qU4kIlXINUY2S
      km2QFS5u7SJLMvNzE+zu7BJK5IgrJpVGl67pkxsfC/rjHyuOzAyweOvt3Pe2HzoSgXCCICBK
      IqIoIYoSU/NLhB2Da9vriKrGfnEfDw/TkQirMhFVpTOoUutKpLQuljTGxFgKBBJCtWAAABus
      SURBVAHPsdhcWaVZK9Hrd5ASE8TDsPHEZdxInFJpm91Sg9m5WcLakfk6jg1H5ol3Ox0isWjQ
      YjwbgRt7kmgkTKPeJJZMICCSjMKVq9fYrLZIhKOkUylESaOxv8F2sUqrWqQ7dMDjRlbWk9eK
      pWM0yxVi8TSiM2BtdZ2e5QX0IY8vR2YTXCoWmZicDFqMGzzfY/FcF1GSEATheqtXB1GUefq+
      3fdcECQE4WtbJjzPQxBFBMB1PSRJDNQAcBw3wUdmD+A6dtAiPIPn+yE+PWFfEARk+dn2ekF6
      6pivVdH66YrxZB2kEYdL4H4AOMgGk+0OhfUtBsjcesddZMdzI3PoITPyAwTAoN/nV//3/4Uf
      /el/iu2F+B8f/whXLj7Mv/rFX+Hsa94wUoJD5DgugQLdBPu+z0Nf/iL7tSrTJ17B7fe8ije/
      7W1Ui7v87n/5NUzzhbW5efHxqOxus7q+jek+tTH1rB6XL19lcH2zOux1Me2nGfd9h0Kh+Iwr
      uU6Py09cYqdYxvl6Q43RZqfywvrbjnhxCHQP4Ps+n/z4xylub/PL/+ZfcdcdL0erXeTUdIrb
      3vjmQy2G+wycLhulAXe9bBHPNdkp7ONJOmp3l1JXJt1pUW7W0KIJ4oJMYWMDx5WZmR3DEjSq
      xQJ9EyYXZvDdPmokR8TcY6sWRe7sI2gRshGBcssgk8vRKRfoWxLLkyEqTY+I7JKMqbQ7Dq12
      HSWUYGbiaBXSfakQ6AzQbre5cuFx9qtlPvPAp/mrD/8+V3aqLN7xat7+Y/80uOWPFOfElM65
      Jy7SNRxcx2btyjWi2RwLS8uYjR2kxCRuv0lvYODKIebSHhUnxeJUkmq1hqSpiB7gexQ3rnB1
      3yNmlGk7Pp16id1SDRsB3A59M8xcxmWjNEQQob6/z97mDsV6CdORaJb2MEYW0ptCoArw4Gcf
      oFrcQ9NC3P+2HyY5e4qHd02+98ffQSyeCE4w36LWGqCLFo16iXLDQBQEfEFAFAVELUI6FrqR
      IikKT5ovBQQgnkxQ375K3QQEkemlW8jFRXqmh9FtI4fipJIJ6FcoVC2MfoWtvRaJmAqIpOIq
      m02LmVSUfqeJHk+hjLZCN4VAN8Ff/vzn+F//2U/yjn/7bq48/jDVa4/y4+94F6/5nu8PtiGe
      7+O6Lh4gSxKOYyOKMuLXrf8pIODjei6uB4osw9MKE/ocxPz4iIiigOM4yIqC77l43tNMob6P
      6/tIoojrOCBKBz6Cm/Rxn+Q4boIDVQDLsvjtX/81tje3uPPuV/LqV7+K5dO3Btgg+3hz7BUg
      CD+A7/vYtoUxHLJb2GJvb5tbbz/L5OSoJMphM/IDBECn0+YPPvg7dGu7DI0hsqpiCjF+/h3v
      ZHx8PEjRjh3HcQYI3A/w8Jc/z97OBp3hkCvXrlEpFrh67iHe8+9/kW63G5hsrj1ka2uX5xse
      PMei033uPAHbtnCv+w8818KyPZxumdpzHu6zv7PO+uYOnYH5nNdrlMscrUCRlw6B+gFKpT3+
      6pMf5fz5x5nIJ9neKWL2+zTbA3oDD8cO7mvvlncoVE3GJycxmkU6hkMsmcXqNDA9gXwug2la
      7NZ26Zs+49Mz9BsVUEI0S2vYQppbX3YLjc0nuLIf4o5Zj4u1DjPZCNPpMHuVOrFUjrFUmG7f
      Zmp+nLVrq8zPT9BodQnHs2jegEpzgOQY6KkInZ5Do1rBFwVmZmfZL+ygRNLEVZtmd0h6PE+z
      WkUORZgczwT27L6dCHQGOPf4o+xsbR60DJVUMsk4oVAEyxf5mZ/9OZKBtWzy2Sw1mQw57FWr
      FJsGuWycTrOD59oUNjeoNVtUqi26hsNyPkyx3qVSrqNoOsmxPIsL86gipLJZZhcWCGsK03OL
      WIMOhY1VfFmlsLcHgCCIqKEoUcXBcERMo8vVK2vsbGwxNjmJb/V47NwqsbCHLcWIRRX2L56j
      JYbZLRZoVCrYggJGn2qrjaqqo6YYL5BAFWD5xCnM4RDBF2iXSwx6PXwlxKmTZ3jNd94XmCPM
      t1p4SpLoWJ5+rYZodljb3MG2umyXOqiSeCNcWhRFJFFAEEXSqQRXr66iCT6F3V0sDwRJpVrY
      Ymi7iOJBGHUorNNpd8mk0wAMWmWeePwJ+mKMdnEDX9ER8AnFkkTDKpISIpfSqNS7N66hxxMM
      Ww2SyRSRRAqnXWC35ZKOh7l2dW2kAC+QQDfBnufxS+9+Fw986u9QJBFB8Gl1DH7lvf+RN7/1
      bcEpgO/h+wdOL891qFbKDPst5MQ8uYQMgoQkSzy5QRAFAc/3cWwbQZKRJQHLslFVDfCxLQtZ
      UUAQwfcQBLAsG0lWkCXhwOfg+Qeh1r6HbbvI8kGOgSCK+J53kH/g+SAICIIPHHTWRJQQAdt1
      URUFx7YQJBVF/sbHtuO4CQ7cCrS3W2Bl5SqeD6lEHFVROXP7y45EauSTuI6F5UBIvzlf3FHh
      OCrAMzbBQfgBVE1nMjfOgw9+gUfqDc7e/Upy9fqRDIPuBWeUOhSetLodNVv9zbx24DOAY1t8
      4L3v4i8feICtSpuZmSk++IcfJZfLBynWseQ4zgCBxxyUSkX++pFLtG0RVdfoGBa9IzDUbq+v
      YfngmB3WNkvPeUy33cJ9nuHDtbp0Bs89mxqDHob11P9sy3xWXaERh0PgOcG6piF4Frrk42oq
      kigSjcaDFotqcQ0hPonW3mCtIjGRFNmttBmbmkEYtqn3XZIhEVVX2NjaJZTIkoqIVCp18rPL
      iMMG9UGO9v46Q0diPJ8GMYZi9zDw0FDY2y+AGqF07Rzq1BlmEjqxdIp2q4U97OMKKrl8nm9i
      PzviBRL4o82O57n1zMswTINmo8X83CxjY8EXh4om8wxaJRqmyFhYYnOvzNLSLHuba6yv75DP
      j1PbL1JY2yQ1v0SzXKRcWEeM53l6U/ne0GY6oVHvW5T2dtguljBaNZr1XTpWhNxYhrHcJHNT
      OUrbBSzXYXdvi9JuBVFREEYGzZtK4AogCAJvetP3EFY8NNkFZ4DvB5/9ISga6qAM0RwAmuhR
      2N1D1KNEkxmi16s3hyMald0CpnfgzErHo88okSJKMpIkIiohpH4JJ5RBAARZp1ffZa9cR8Bh
      r1RFxGZnaxvDEsnksuxtXqNvjRTgZhL4JhgO/AFvv//V1OpVfvLn3sFP/bN3BG4Fcl33IP5e
      EPF9DwEf07JRNR18H0kScV0XURQwDRNJUZFEEK7XA3rSl+D73kEyDQKea4MoIwo+IOI6Fh4i
      iiRg2h6qDJbjocgKnmvjIV5vFHI4n/k4boID3wPAgTf1zntey9l7XsV33x+cA+zpPNOcdvA6
      FHrycQnPOEYPPbuLiyCI13+40o0zRPGZX46oPtX4InT9djduMaoTdCgEng/wJINBn2vXNqjV
      mrzhDa85Uo6w48JxzAcIvE8wHIRFP/jgGr/1gU9y512v4m3xBOHwqDdWEBy3JVDgm+Anicdj
      9FoN5qeSaFqwIQeO0WPlykXOX7hIo/vMGH3Psej2ngrs9zwH236Owv+eQ6XeAKC2t8XlK1co
      1Ts3Ve4R3zhHYg8gCAKKJPHTP/Ym3vLmVwWeEyxpYSYn4mwXJcJ+j54l06qUyaXjDDwP2/QY
      dhvYvozo1ri2YXPH2ZO0KmXUSJpkyKNab1Hru4xn0nQ7A+aWT6BLEqWddXqGgyBKKOEEMcmk
      2RkSzeZRBZdELEy70cJ0LFwlijBo44oa4+kw5XoLLZJCsVrUByaJZI7xdCzQZ/XtzpFQAN/3
      +fKDX+CN3/u9JBLxwDfBgiAiyRKSJOP7JrurKzRafTrDPtlkjGq9j9WpMT63TDSWYnJSxSyu
      0hKzDHc26YVVJufn6O1VALCGHTY3Nhgbm6TVG5KPxulEwpiVOl3f49SJRVaurRGSwGzLWILO
      dt3kjkmPq+0BmldH1+cY9HqsbZVYzETJLS5R3CmMFOBb5EgsgTzP48Spk8zMzQb+4/9q9Eia
      /f0SJ05OsL/bIBI6WJ6N5/Lsbq9iORKteglfDWH2umTHxhE8i/1SiYF1sDTyPA/LsnBcF1GS
      kWUZWZEPwqitATs7W3himNxYkkvbbabTKmPj44QiEXzLQI+k6O/v4OhRZNE/mD0U+dDMoy9l
      joQfoLCzg+95zM7PBy3KDXzfw/NAEgVs20ZSFBzHQZElPM/HsQ9s+LqmYAyHKJqObZoIkoIi
      gWnZyKqGKks4lonluMiKiiQK14tsge/5bKytMzkzjabrmK0SxZ7KiZkMrg+SIGCZBo4voKky
      hmmhyMqBY00U8TzvRbWoHEc/wJFQgM2NTaZnpm8Uwzpqs8DNxHGc65/bxzRMFE1DDOjzH3sF
      CMIP0O91ufz4lxFEkeUzd6KHwmiadqyU4Kgw8gME4Afo97o88cVPk7W3+MLfxpmZWube+3+I
      l995N8KoQtyhc9xmgMDLo/d7XZr9FuH8CfTKPvWvPMaHz19m/e3/mB98+48EYhJ1jB7rW9tY
      NoxP51CJkko9s1S777kUttZo9SxS41PM5NPPfTHfo93tk4iPrDVHkUAVYDAY8K7/4xdQwlGM
      xARRscGab9Cu9dn4yEf4wbf/SCBySVqYiXyMnaJEVDG5dL5EZjrD7FiMYqVBNJkhHY8wOTtN
      5bF1JsbiVEp7WJ7I2Ficva0Stu8iSzJjk1MMTROv0qXVHRBK5YkKQ5p9i1A0QTZ5BDtjHiMC
      XWOEQiFUPcxWocrKo5+j0obV7RrnL1whmUwFtg8QBBH5uh9AFEVSYzn8bpvVzWtYns/mZgFf
      EJBlGUmSkEUB2xyyfu0qlWYVhziWbTGdkinWe+yVyuzXWkxO52jul9gp1sikkjTqlUA+34in
      CFQBarUaFy6vIDo9fuAH3oqshREEEVFW+Kmf+dmjsREWBFRVQ5ZEdD2EMTQZz409s1S502Wn
      3Cca0vB8UBQVRVHR1Kd1lBQlNE1FFERk32Jndw87mLjDEU8jUDNou93mfe/7NR77ypfwnR6t
      ZoPCfpNffPd/4F/8i38ZaEiE77m4noAk+XiecFDPR4TBwEBWNXRVAXxs20WRJYbDAT4imq7C
      9TwAWRRwrr8WOKj/7zguzWqZfr+Dq42zNHN0ShgeezNoEDiOw0c+/CE++ecfIxxSeOWrvpMf
      /KEfJp+fCFKsm4rrWAwtl0g4dNObXnwjHHsFCCofwPc8SuUyf/03f8tP/NiPomna1z9pxIvO
      yA8QUD5At9fjA3/6F3z5S1/i9jO38pa3vDkQOUYcPz/AkfA0PXFllUrPoemr/LcP/j7NZjNg
      iXya5T3Wt3ax3edO0C+WSlj9PsPRTvbbmiMRDl1vdlATY4jGkPnF0ySTyWAFcjqs7HS489Y5
      rGEbU0ngG10QXLq9IeF4ltJ+iWRIxxFFasVtbEdkajrHXrGCKEoHsU1ft6neiKA5EjOAgM/l
      c4/TtRxuv/VM0OKAFGN+XOb85WsMTIviXpHCbhHBdahXSlxZ2wSgX6vS6vXpDB2yap9StUGX
      CLh9hqPGvt8WHAkF6Leb1C0TPRrnB976fcHb/30H05NIqg59P4RVWUNM5Nnb3iEcT1wva/IU
      qqqhqjK+D5qmP6s96oijy5FYAk1P5HBqJd74uteQPAoxM4JMdmwML5sjEg1jR+5BVHUYuxXD
      dpma1hAFH0kQ8QUBUkkkwWcGER8B0Z9HGFW1+LbgSCjArWdu4S33vZqf/Ef/E4pyBEQSRCLR
      pxRRC4UPXkghlK9hoX1K8iMxsY54ARwJP4DneTz4hc/SbDYZz+WZm5snnc6M/AGHzMgPEJAf
      4NKli3z4jz9Iq91D8F0yyRj503fz3nf/n4Sfo+raiJvHyA9wyAyHQ/7oD3+PdreHh4/jOmyX
      2zTt4DbCvt2n3bcAn2azSbfd4YZNx3Npd3vf8DWNdoWVjT1c36e6t8XGVoGB+cLawLZqNYxh
      m/6oWfCLTuAL7gc+8wDnL11A0cOkVYtyw2Pow3e/9tWBjf6CKLC1sc3tJ9LsVgZMJnVkuUWj
      PSCeSGOYFqpfp1TrkMlPYjarDG2b1PgkRruOL+uMjaVxBh2KlTrRRIrtC1eIL50GfFptg6n5
      SS5fWWVxKo3hQCabplOr4atRsLvYqExk4+xX6tSKZeZPTuL5YfZrNUQ1RELz2a/3SOdyxF7i
      vctuJoHOAK1Wi/e//zeo19v0G2XcYQd72COUzvPGV90dnGBSGJ0hu/tN8pNpSrt71IoFaj0T
      EYfdUpmN7V0mJrLsbKxRqXdIpcJUS7usb+yCKIIPezs7JLLj7O/sEk4kyaYTiEC/VebC5VUS
      qRSW0WfzyhV26xXWNveJRjSG3Q5XHznHRnkXXwoT1lWMxi7lRoeNQglRlLi6soLAkLX15+5e
      M+KFEagCfOhDH+LiE+fZ396iXiyiOCArOpOTU8RjwWZKTeWjXN1sEI8cpEJGxyZI0GG9cFDu
      UBF9Gs0WoqIfhEdrGoKvMDs/xc7qVQwXFFmg02rhSiq6pqOHdAQBoukJ7jp7Fydmk+zstUnH
      Ivg+jOXyqEKPcsMmoav4AvQ6Lbp940AoJcL89BhrV1aQdQ3TkZmceJ5UzBEviEDDoc89cZ53
      vONfc+mJxxB8C11TiWbz/M8/+XP8X+/8+UArRHueQ39gEo2GsU0bcBkaNqFw5CDWX/DoDUxC
      kQiC7yHLEq7jMDQMBFEhEg7heza93gA1FEEWfKTrHV9s20G+/nrQ6+J6AnokBB7Iskiv2wUk
      wlGdfrePKCuENAnXlzCHA0RZRVcEuv0hejiKrr44K9ljHw4dBLZt88ijj/Hxj32ch778ZSbn
      Fvivv/nrN7qojzg8jr0CBJYP4Ps8+uhD7O0VyGbznDhximQyedMe1IjnZuQHCMgPsLa2yl9/
      /AOEvA6fbtgYtsLs7ffy3n//biLhcCAyHVeO2wwQuBnUMk3+5A9/h73tLWKyz9APU231kLsm
      3vPE4t9sHKPH5nYB24XsRA5NDJNI6M86znNtSrsFfD3B5HiGrx/9bFGvm2QyMarFbbq2xMRE
      ntCz1vAezWaXVCrxHPd0QZKCd+C8RAhcAb74xS/wuc99Ds+VaPQ7iJpH1xL5ru94DdFoJBCZ
      JDVMbjzMTlEmrAy5dnmfzFSGqUyU/WqTSDJNKhZia+UysZlThAULx+hSa/WIRKMMe30kLUxY
      NKm1h4TiSeKyS6PfpFpXyGRi1No9FuemuXj5KstzeXqmT0zxaHQNxqdm8FwHo9+i1uiSyOax
      e3UcQaaxuoI9vcDpyQkUaZRv8K0S6EDS7/d533/+z7TbXfqGiy9K9Dsd5PQk97/23uDqAoki
      siIjyTKSKBKOpTCbNdY2VuhbFqurW3h4GI5MVDRYXd+kV91hu+mhyQKtRpVHn7hAo1ZGiyWp
      litsbBdIxGPI1ytdDFoVzl9eJZZIsLKyiq6rbJdqZFMRtrcK1GoV1q9cw3Is1q6eo1AdEotG
      iYQjJFMJRr/9F4dAFeBjf/YxHnv0Uar1Nvawz161Q3PoMZafIh10VtiTCAKhcBhVllE0Dc+F
      qek8AiLREOxWOoi+gy9I5CensOo7DJUUuiohSjLhcAhJFMCzabc7ONeXdZH0BHefPcvJuQni
      6XHS8QiC79DpdlHUg+WWqqm4iExNTWMbPdrtLnpYpdPu443SDV4UAl0C3fmKV7C4fAsXzj9O
      rdFB13TUSJQzi/PoAfcJ08M5lhZAlmFyUgB/AVGETrePoocREJhZOkW73UHIpImGVeICSLFl
      FjoDxMmXEdZkRElmcX4WwZugZ1icXD5Y1i0uLB7cSJAO/i9KnFxeZmA6ZHSZ1Y0Op08t0O0P
      0MMx/v/27uS3jTKM4/h3Zjze6yR2s7RpkrqJ6aI0KSIHEBJQcYE7B049I8QJcai4ceAKByQk
      jpw4tELiBieEhKClREW0UbMvdh07XpLYHtsznuXl0AapaqU2TdtJ5ffzB7x6Zfvneed9Zt5n
      Mh7HchTiqQk0oy2bYzwjvtcBOp0ON27McuXqVW5cv8bRoWG++/YbhoYG/ZyWr2zLRGg6wRfc
      K1jWAXzsE+w4No16HU0LcCThf5+wbiTrAD7VATqWxY9ff8nIrX+4JnTe+vgTZt58R4bABy/z
      FeD31V3cfa5nfN8Gre1s89UXn9P46QpF0+a6o/LbyjIffXaZ9z/40JcQ7NUBHA9SxwYJqzES
      iUe9nSbY2iyQOnacwP1pblerJFP7O++zVq0SS6X8/zJecrlah84+E+DrLpAQgl9++B6l00aL
      hZiLRRg+eoQLM1PM3/zTt3lpwSgDA1Fc7wjRQJuVhVWymyUcq0n+bp5dow2AZ26zsbZCvmri
      mAaF4hbZfJFmvcrGRhajbdPYrVIsVihv5cluZDHMDpXSJvliBeFYFItFsus55PFa/vA9AHqr
      wWRmnNM9veRrDbzJScKVAucvTPs2L0VV0fUAWkBHU1XCsQTtapnl1QUM02RxcRUPKBUq9I+m
      qZVyrK2uE4nH0VWP9Y0iyb44a9ksd+ZuE4xGKW6VSIYd1goFlpcL7GzMM7d+F5sHj1GXXixf
      P/mFuVv88evPbK0uUdmqI3rD1BZu0hBRRt87JAdLKQrRWBzRNnB0cITKiZHjKMJlu2agJ3Q6
      rQZqSKPZMOi4grDq0TRaaAGdntQgyUSUcihCPBpGaQv0gEJ8cBSNDla7RduU7zr6xdcATJw5
      x8gbF9ktbjBxIkFdhEhNvc6lTy8zmh73c2qEo4OcSoO+Vwfw0qga1GoN9EgEBZXxs+cJhYLY
      JywQHnWjTSaTIaQJjKbF+EAPinvvx51OpyGgkQkrOMkYpgM9iRiNeoP+VAb53Ks/fK8D2LbN
      7dm/Ka+vkRgZ49WZGYLBoNwB8sHLXgdYKTf33Vn00NQBJP/JOoBPdQDp8Ojv78e2bXRdfy7j
      H7ax5WPl0kOeZ2+2wza2DID0kOd5GMFhG1tuQEuP5LkuHqCpKkJ49069VtQDPYW6N44CuK6H
      pqnPZLNDeB6eEPevAALPE6iq9kRzlQGQHsHh39lZgok+RseOs3R7HkfRmX5tiuBT97UULN/8
      CzM5StKtUW2axFMnOTV88PvOUiFL3Wji6n0ErApNy2Vw7DRDfY9/n1wugaQHeJ6LZ7fYqRnY
      nkKwuUloZJozRxXyjf2PJ4SH67oYpRydUJKAcNi1BOenpjGquQPNVXgerufR19uD0WqhY2Pp
      vZzLpNneLj/RGPIKID1gp7SJG+zl7XcvUt/KcbdSxo1YmLYg+BTLd8c0yJd3KeXWsCybXWKc
      7I8jPBchDnY/0G7sUGl6DA+lODuR5s5yjkCkB9dz7y+0Hs/3Qph0eOwVwjzHYmlhEdNVOPVK
      hs2leSwtxuTZcdQDrNntVoNq2yHYqZEr1TiWPs1A4uHTNvZrfXGOhunQMziK2iyz0+wwNnGG
      ROTx/+8yANL/9gLQTeQ9gNTVZACkriYDIHU1GQCpq8kASF1NBkDqajIAUleTAZC6mgyA1NVk
      AKSuJgMgdbX/ABtWj2hgKNi/AAAAAElFTkSuQmCC
    </thumbnail>
  </thumbnails>
</workbook>
