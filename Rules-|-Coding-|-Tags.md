A rule can modify only the form (or forms) that matched the condition of the rule. Form tagging allows any form to be updated once it has been tagged. Consider the following set of rules:

    <rule>
      <name>Tag base effects</name>
      <from>ALCH</form>
      <where>
        Source.EditorId == "FireBrandWine"
      </where>
      <select>
        foreach (var effect in Source.Effects)
          effect.BaseEffect.Tag("BaseEffectUsedByFireBrandWine");
      </select>
    </rule>
    <rule>
      <name>
    </rule>