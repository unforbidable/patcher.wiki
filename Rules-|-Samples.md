This page showcases a few samples of rule files.

### Change a game setting

The following rule updates the game setting value to 5 times the original value. Note that it is usually better to set an absolute value because if some other plugin already changed the value the result will not be what was intended.

    <?xml version="1.0" encoding="UTF-8"?>
    <rules>
      <rule>
        <name>Set fBribeScale to 5x original value</name>
        <from>GMST</from>
        <where>
          Source.EditorId == "fBribeScale"
        </where>
        <update>
          Target.Value = Source.Value * 5;
        </update>
      </rule>
    </rules>

