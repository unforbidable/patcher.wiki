This page showcases a few samples of rule files.

### Change two game setting

The following rules update a game setting value to 5-times the original value and another to value `1.5`. 
```XML
<?xml version="1.0" encoding="UTF-8"?>
<rules>
  <rule>
    <name>Change fBribeScale</name>
    <description>Set fBribeScale to 5x original value</description>
    <from>GMST</from>
    <where>
      Source.EditorId == "fBribeScale"
    </where>
    <update>
      Target.Value = Source.Value * 5;
    </update>
  </rule>
  <rule>
    <name>Change fBribeCostCurve</name>
    <description>Set fBribeCostCurve to 1.5</description>
    <from>GMST</from>
    <where>
      Source.EditorId == "fBribeCostCurve"
    </where>
    <update>
      Target.Value = 1.5f;
    </update>
  </rule>
</rules>
```
It is usually better to set an absolute value instead of adding or multiplying because if some other plugin already changed the value the result might not end up as intended. `Source` form does not necessary represent the form in state of creation. If another plugin overrode it or a previous rule already changed it it might be in a completely different state.

Notice letter `f` right after `1.5` which is necessary when assigning floating point numbers.

### Making all shields playable
The following simple rule will make all shields playable:
```XML
<?xml version="1.0" encoding="UTF-8"?>
<rules>
  <rule>
    <name>Make non-playable shields playable</name>
    <from>ARMO</from>
    <where>
      Source.IsShield &amp;&amp; !Source.IsPlayable
    </where>
    <update>
      Target.IsPlayable = true;
    </update>
  </rule>
</rules>
```
The rule is applied only to shields that are non-playable. Notice logical operator `&&` needs to be written as `&amp;&amp;` in a XML file.