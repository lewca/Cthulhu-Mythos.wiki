<xs:element name="cthulhuMythos">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="cursedObject" type="xs:string" minOccurs="0"/>
                <xs:element name="oldOnes" type="xs:decimal" minOccurs="0"/>
                <xs:element ref="cm:modsSection" minOccurs="0"/>
                <xs:element ref="cm:dcSection" minOccurs="0" />
            </xs:sequence>
        </xs:complexType>
</xs:element>