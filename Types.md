There are a 4 different options for the precision of the heading returned. The options are 0, 1, 2, and 3 as integers and are available as in the string and integer functions. The table below shows which headings will be outputted under each type. For everything except North, the input must be above the minimum value and below the maximum. For North, it must be above the minimum or below the maximum.

For types 0, 1, and 2, if the input degrees are exactly at the point in between headings, then `0` or `ERR` will be output. The best way around this is to round your degrees or find one hundredth above or below the degrees should you get an error response.

## Type 0
<table>
  <tr>
    <th>Integer</th>
    <th>String</th>
    <th>Long name</th>
    <th>Minimum Degrees</th>
    <th>Maximum Degrees</th>
  </tr>
  <tr>
    <td>1</td>
    <td>N</td>
    <td>North</td>
    <td>315.00° (NW)</td>
    <td>45.00° (NE)</td>
  </tr>
  <tr>
    <td>9</td>
    <td>E</td>
    <td>East</td>
    <td>45.00° (NE)</td>
    <td>135.00° (SE)</td>
  </tr>
  <tr>
    <td>17</td>
    <td>S</td>
    <td>South</td>
    <td>135.00° (SE)</td>
    <td>225.00° (SW)</td>
  </tr>
  <tr>
    <td>25</td>
    <td>W</td>
    <td>West</td>
    <td>225.00° (SW)</td>
    <td>315.00° (NW)</td>
  </tr>
</table>

## Type 1
<table>
  <tr>
    <th>Integer</th>
    <th>String</th>
    <th>Long name</th>
    <th>Minimum Degrees</th>
    <th>Maximum Degrees</th>
  </tr>
  <tr>
    <td>1</td>
    <td>N</td>
    <td>North</td>
    <td>337.50° (NNW)</td>
    <td>22.50° (NNE)</td>
  </tr>
  <tr>
    <td>5</td>
    <td>NE</td>
    <td>Northeast</td>
    <td>22.50° (NNE)</td>
    <td>67.50° (ENE)</td>
  </tr>
  <tr>
    <td>9</td>
    <td>E</td>
    <td>East</td>
    <td>67.50° (ENE)</td>
    <td>112.50° (ESE)</td>
  </tr>
  <tr>
    <td>13</td>
    <td>SE</td>
    <td>Southeast</td>
    <td>112.50° (ESE)</td>
    <td>157.50° (SSE)</td>
  </tr>
  <tr>
    <td>17</td>
    <td>S</td>
    <td>South</td>
    <td>157.50° (SSE)</td>
    <td>202.50° (SSW)</td>
  </tr>
  <tr>
    <td>21</td>
    <td>SW</td>
    <td>Southwest</td>
    <td>202.50° (SSW)</td>
    <td>247.50° (WSW)</td>
  </tr>
  <tr>
    <td>25</td>
    <td>W</td>
    <td>West</td>
    <td>247.50° (WSW)</td>
    <td>292.50° (WNW)</td>
  </tr>
  <tr>
    <td>29</td>
    <td>NW</td>
    <td>Northwest</td>
    <td>292.50° (WNW)</td>
    <td>337.50° (NNW)</td>
  </tr>
</table>

## Type 2
<table>
  <tr>
    <th>Integer</th>
    <th>String</th>
    <th>Long name</th>
    <th>Minimum Degrees</th>
    <th>Maximum Degrees</th>
  </tr>
  <tr>
    <td>1</td>
    <td>N</td>
    <td>North</td>
    <td>348.75° (NbW)</td>
    <td>11.25° (NbE)</td>
  </tr>
  <tr>
    <td>3</td>
    <td>NNE</td>
    <td>North-northeast</td>
    <td>11.25° (NbE)</td>
    <td>33.75° (NEbN)</td>
  </tr>
  <tr>
    <td>5</td>
    <td>NE</td>
    <td>Northeast</td>
    <td>33.75° (NEbN)</td>
    <td>56.25° (NEbE)</td>
  </tr>
  <tr>
    <td>7</td>
    <td>ENE</td>
    <td>East-northeast</td>
    <td>56.25° (NEbE)</td>
    <td>78.75° (EbN)</td>
  </tr>
  <tr>
    <td>9</td>
    <td>E</td>
    <td>East</td>
    <td>78.75° (EbN)</td>
    <td>101.25° (EbS)</td>
  </tr>
  <tr>
    <td>11</td>
    <td>ESE</td>
    <td>East-southeast</td>
    <td>101.25° (EbS)</td>
    <td>123.75° (SEbE)</td>
  </tr>
  <tr>
    <td>13</td>
    <td>SE</td>
    <td>Southeast</td>
    <td>123.75° (SEbE)</td>
    <td>146.25° (SEbS)</td>
  </tr>
  <tr>
    <td>15</td>
    <td>SSE</td>
    <td>South-southeast</td>
    <td>146.25° (SEbS)</td>
    <td>168.75° (SbE)</td>
  </tr>
  <tr>
    <td>17</td>
    <td>S</td>
    <td>South</td>
    <td>168.75° (SbE)</td>
    <td>191.25° (SbW)</td>
  </tr>
  <tr>
    <td>19</td>
    <td>SSW</td>
    <td>South-southwest</td>
    <td>191.25° (SbW)</td>
    <td>213.75° (SWbS)</td>
  </tr>
  <tr>
    <td>21</td>
    <td>SW</td>
    <td>Southwest</td>
    <td>213.75° (SWbS)</td>
    <td>236.25° (SWbW)</td>
  </tr>
  <tr>
    <td>23</td>
    <td>WSW</td>
    <td>West-southwest</td>
    <td>236.25° (SWbW)</td>
    <td>258.75° (WbS)</td>
  </tr>
  <tr>
    <td>25</td>
    <td>W</td>
    <td>West</td>
    <td>258.75° (WbS)</td>
    <td>281.25° (WbN)</td>
  </tr>
  <tr>
    <td>27</td>
    <td>WNW</td>
    <td>West-northwest</td>
    <td>281.25° (WbN)</td>
    <td>303.75° (NWbW)</td>
  </tr>
  <tr>
    <td>29</td>
    <td>NW</td>
    <td>Northwest</td>
    <td>303.75° (NWbW)</td>
    <td>326.25° (NWbN)</td>
  </tr>
  <tr>
    <td>31</td>
    <td>NNW</td>
    <td>North-northwest</td>
    <td>326.25° (NWbN)</td>
    <td>348.75° (NbW)</td>
  </tr>
</table>

## Type 3
<table>
  <tr>
    <th>Integer</th>
    <th>String</th>
    <th>Long name</th>
    <th>Minimum Degrees</th>
    <th>Maximum Degrees</th>
  </tr>
  <tr>
    <td>1</td>
    <td>N</td>
    <td>North</td>
    <td>354.38°</td>
    <td>5.62°</td>
  </tr>
  <tr>
    <td>2</td>
    <td>NbE</td>
    <td>North by east</td>
    <td>5.63°</td>
    <td>16.87°</td>
  </tr>
  <tr>
    <td>3</td>
    <td>NNE</td>
    <td>North-northeast</td>
    <td>16.88°</td>
    <td>28.12°</td>
  </tr>
  <tr>
    <td>4</td>
    <td>NEbN</td>
    <td>Northeast by north</td>
    <td>28.13°</td>
    <td>39.37°</td>
  </tr>
  <tr>
    <td>5</td>
    <td>NE</td>
    <td>Northeast</td>
    <td>39.38°</td>
    <td>50.62°</td>
  </tr>
  <tr>
    <td>6</td>
    <td>NEbE</td>
    <td>Northeast by east</td>
    <td>50.63°</td>
    <td>61.87°</td>
  </tr>
  <tr>
    <td>7</td>
    <td>ENE</td>
    <td>East-northeast</td>
    <td>61.88°</td>
    <td>73.12°</td>
  </tr>
  <tr>
    <td>8</td>
    <td>EbN</td>
    <td>East by north</td>
    <td>73.13°</td>
    <td>84.37°</td>
  </tr>
  <tr>
    <td>9</td>
    <td>E</td>
    <td>East</td>
    <td>84.38°</td>
    <td>95.62°</td>
  </tr>
  <tr>
    <td>10</td>
    <td>EbS</td>
    <td>East by south</td>
    <td>95.63°</td>
    <td>106.87°</td>
  </tr>
  <tr>
    <td>11</td>
    <td>ESE</td>
    <td>East-southeast</td>
    <td>106.88°</td>
    <td>118.12°</td>
  </tr>
  <tr>
    <td>12</td>
    <td>SEbE</td>
    <td>Southeast by east</td>
    <td>118.13°</td>
    <td>129.37°</td>
  </tr>
  <tr>
    <td>13</td>
    <td>SE</td>
    <td>Southeast</td>
    <td>129.38°</td>
    <td>140.62°</td>
  </tr>
  <tr>
    <td>14</td>
    <td>SEbS</td>
    <td>Southeast by south</td>
    <td>140.63°</td>
    <td>151.87°</td>
  </tr>
  <tr>
    <td>15</td>
    <td>SSE</td>
    <td>South-southeast</td>
    <td>151.88°</td>
    <td>163.12°</td>
  </tr>
  <tr>
    <td>16</td>
    <td>SbE</td>
    <td>South by east</td>
    <td>163.13°</td>
    <td>174.37°</td>
  </tr>
  <tr>
    <td>17</td>
    <td>S</td>
    <td>South</td>
    <td>174.38°</td>
    <td>185.62°</td>
  </tr>
  <tr>
    <td>18</td>
    <td>SbW</td>
    <td>South by west</td>
    <td>185.63°</td>
    <td>196.87°</td>
  </tr>
  <tr>
    <td>19</td>
    <td>SSW</td>
    <td>South-southwest</td>
    <td>196.88°</td>
    <td>208.12°</td>
  </tr>
  <tr>
    <td>20</td>
    <td>SWbS</td>
    <td>Southwest by south</td>
    <td>208.13°</td>
    <td>219.37°</td>
  </tr>
  <tr>
    <td>21</td>
    <td>SW</td>
    <td>Southwest</td>
    <td>219.38°</td>
    <td>230.62°</td>
  </tr>
  <tr>
    <td>22</td>
    <td>SWbW</td>
    <td>Southwest by west</td>
    <td>230.63°</td>
    <td>241.87°</td>
  </tr>
  <tr>
    <td>23</td>
    <td>WSW</td>
    <td>West-southwest</td>
    <td>241.88°</td>
    <td>253.12°</td>
  </tr>
  <tr>
    <td>24</td>
    <td>WbS</td>
    <td>West by south</td>
    <td>253.13°</td>
    <td>264.37°</td>
  </tr>
  <tr>
    <td>25</td>
    <td>W</td>
    <td>West</td>
    <td>264.38°</td>
    <td>275.62°</td>
  </tr>
  <tr>
    <td>26</td>
    <td>WbN</td>
    <td>West by north</td>
    <td>275.63°</td>
    <td>286.87°</td>
  </tr>
  <tr>
    <td>27</td>
    <td>WNW</td>
    <td>West-northwest</td>
    <td>286.88°</td>
    <td>298.12°</td>
  </tr>
  <tr>
    <td>28</td>
    <td>NWbW</td>
    <td>Northwest by west</td>
    <td>298.13°</td>
    <td>309.37°</td>
  </tr>
  <tr>
    <td>29</td>
    <td>NW</td>
    <td>Northwest</td>
    <td>309.38°</td>
    <td>320.62°</td>
  </tr>
  <tr>
    <td>30</td>
    <td>NWbN</td>
    <td>Northwest by north</td>
    <td>320.63°</td>
    <td>331.87°</td>
  </tr>
  <tr>
    <td>31</td>
    <td>NNW</td>
    <td>North-northwest</td>
    <td>331.88°</td>
    <td>343.12°</td>
  </tr>
  <tr>
    <td>32</td>
    <td>NbW</td>
    <td>North by west</td>
    <td>343.13°</td>
    <td>354.37°</td>
  </tr>
</table>
