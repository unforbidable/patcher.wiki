This page showcases a few samples of rule files.

### Change a game setting

The following rule updates a game setting value to 5 times the original value. 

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

Note that it is usually better to set an absolute value because if some other plugin already changed the value the result might not end up as intended.