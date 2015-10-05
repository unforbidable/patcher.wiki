A rule can modify only the form (or forms) that matched the condition of the rule. Form tagging allows any form to be updated once it has been tagged. Consider the following set of rules:

    <rule>
      <name>Tag base effects</name>
      <from>ALCH</form>
      <where>
        // Find the FireBrandWine potion
        Source.EditorId == "FireBrandWine"
      </where>
      <select>
        // Tag each base effects it is using
        foreach (var effect in Source.Effects)
          effect.BaseEffect.Tag("MagicEffectUsedByFireBrandWine");
      </select>
    </rule>
    <rule>
      <name>Add keyword to Magic Effects Used By FireBrandWine</name>
      <from>MGEF</from>
      <where>
        // Find magic effects tagged by the previous rule
        Source.HasTag("MagicEffectUsedByFireBrandWine")
      </where>
      <update>
        // Add keyword to each magic effect
        Target.Keywords.Add("UsedByFireBrandWineKeyword");
      </update>
    </rule>

