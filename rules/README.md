<group name="local,windows,">

  <rule id="100100" level="12" frequency="6" timeframe="120">
    <if_matched_sid>60122</if_matched_sid>
    <same_field>win.eventdata.targetUserName</same_field>
    <description>High severity: Repeated Windows failed login attempts for the same user.</description>
    <group>authentication_failed,windows,brute_force,</group>
  </rule>

</group>
