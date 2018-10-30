## Plan
_I want a detailed plan, like, what sort of approach did you use. Explain what you intended if you can._

Started out by searching up shaders/properties/subshaders
https://docs.unity3d.com/Manual/SL-SubShaderTags.html

https://docs.unity3d.com/Manual/SL-Properties.html

-might need?
https://docs.unity3d.com/Manual/SL-CullAndDepth.html

-blending
https://docs.unity3d.com/Manual/SL-Blend.html

^much help

-transparency video
https://unity3d.com/learn/tutorials/topics/graphics/making-transparent-shader

^Definitely helped

https://docs.unity3d.com/Manual/SL-VertexFragmentShaderExamples.html

^ Really really helped


## Execution
_Explain what you actually did. Use sample/snippets of code. How was this implemented? Where did you put the code?_ 


Shader "Custom/State_Correct"
{
	Properties
	{
		_AlbedoTransparency("AlbedoTransparency", 2D) = "white" {}
		_AO("AO", 2D) = "white" {}
		_BumpMap("Normal Map", 2D) = "bump" {}
		_Specular("Specular", 2D) = "white" {}
		_TintColor("Tint Color", Color) = (0,1,0,1)
		_Transparency("Transparency", Range(0.0, 0.75)) = 0.25
	}
		SubShader
	{
		Tags{ "Queue" = "Transparent" "RenderType" = "Transparent" }
		LOD 100

		ZWrite On
	//	Blend SrcAlpha OneMinusSrcAlpha //will make it completely dissapear 
		Blend One OneMinusSrcAlpha

		Pass
	{
		CGPROGRAM
		#pragma vertex vert
		#pragma fragment frag
		#include "UnityCG.cginc"
			
		struct appdata
		{
			float4 vertex : POSITION;
			float2 uv : TEXCOORD0;
		};

		struct v2f
		{
			float2 uv : TEXCOORD4;
			float4 pos : SV_POSITION;
			float3 worldPos : TEXCOORD0;
			half3 tspace0 : TEXCOORD1;
			half3 tspace1 : TEXCOORD2;
			half3 tspace2 : TEXCOORD3;
		};

		sampler2D _AlbedoTransparency;
		float4 _AlbedoTransparency_ST;
		sampler2D _BumpMap;
		float4 _BumpMap_ST;
		sampler2D _AO;
		float4 _AO_ST;
		sampler2D _Specular;
		float4 _Specular_ST;
		float4 _TintColor;
		float _Transparency;
		float _Smoothness;
		
		v2f vert(float4 vertex : POSITION, float3 normal : NORMAL, float4 tangent : TANGENT, float2 uv : TEXCOORD0)
		{
			v2f o;
			o.pos = UnityObjectToClipPos(vertex);
			o.worldPos = mul(unity_ObjectToWorld, vertex).xyz;

			half3 wNormal = UnityObjectToWorldNormal(normal);
			half3 wTangent = UnityObjectToWorldDir(tangent.xyz);

			half tangentSign = tangent.w * unity_WorldTransformParams.w;
			half3 wBitangent = cross(wNormal, wTangent) * tangentSign;

			o.tspace0 = half3(wTangent.x, wBitangent.x, wNormal.x);
			o.tspace1 = half3(wTangent.y, wBitangent.y, wNormal.y);
			o.tspace2 = half3(wTangent.z, wBitangent.z, wNormal.z);

			o.uv = uv;

			return o;
		}

		fixed4 frag(v2f i) : SV_Target
		{
			half3 tnormal = UnpackNormal(tex2D(_BumpMap, i.uv));
			half3 worldNormal;
			worldNormal.x = dot(i.tspace0, tnormal);
			worldNormal.y = dot(i.tspace1, tnormal);
			worldNormal.z = dot(i.tspace2, tnormal);

			half3 worldViewDir = normalize(UnityWorldSpaceViewDir(i.worldPos));
			half3 worldRefl = reflect(-worldViewDir, worldNormal);
			half4 skyData = UNITY_SAMPLE_TEXCUBE(unity_SpecCube0, worldRefl);
			half3 skyColor = DecodeHDR(skyData, unity_SpecCube0_HDR);
			
			fixed4 c = 0;

			c.rgb = skyColor;
			fixed3 albedo = tex2D(_AlbedoTransparency, i.uv).rgb + _TintColor;
			fixed ao = tex2D(_AO, i.uv).r;

			c.rgb *= albedo;
			c.rgb *= ao;
			c.rgb *= _Transparency;

			return c; 	
		}
		ENDCG
		}
	}
}



## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._

Okay to start, this is the green shader(correct object placement), following the unity documentation on adding multiple textures i was able to do that properly and integrate the transparency once i had that figured out. Things would break by silly mistakes by misspellings and forgetting the ; because of course.

## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._

Misspellings and forgetting ; 

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

1. Reviewing my code and making sure things are spelled correctly, and looking back at the console in Unity to further understand the problem.

## BUGS 


## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

1.hope to fix the green shader by adding the specular map if possible
2. get the red shader(incorrect object placement) to blink/pulsate to indicate to the player they did really wrong

## BUGS 