A rule can modify only the form (or forms) that matched the condition of the rule. Form tagging allows any form to be updated once it has been tagged. Consider the following set of rules:

    <rule>
      <name>Tag all magic effects used by FireBrandWine</name>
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
      <name>Add a keyword to magic effects used by FireBrandWine</name>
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

The set of rules above demonstrates how to update forms that are referenced by a specific form or by a specific group of forms depending on how broad the condition of the first rule is.

Forms tagged in one rule can also be used as references in another rule. The following rule will create a new Form List (`FLST`) and add all Magic Effects (`MGEF`) that were tagged above to it:

    <rule>
      <name>Add magic effects used by FireBrandWine to a new form list</name>
      <insert into="FLST">
        // Set Editor ID of the new form list
        Target.EditorId = "MyListOfFireBrandWineEffects";
        // Copy the list of tagged forms to the form list
        Target.Forms = Forms.FindAllHavingTag("MagicEffectUsedByFireBrandWine");
        // Print a helpful message
        Debug.Message("Added " + Target.Forms.Count + 
          " effects to new form list " + Target);
      </insert>
    </rule>

