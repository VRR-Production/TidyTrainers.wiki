## Plan
_I want a detailed plan, like, what sort of approach did you use. Explain what you intended if you can._
Building off what Stephen made I modified the shader to no longer lerp between 2 textures and instead use a Render texture as an alpha channel for the textures. Wherever the render texture is green the dirt texture becomes completely transparent.

## Execution
_Explain what you actually did. Use sample/snippets of code. How was this implemented? Where did you put the code?_ 
Code coming soon
`Shader "Custom/Transition Shader" {

	Properties{
	_CleanAlbedo("Clean Albedo", 2D) = "white" {}
	_CleanNormal("Clean Normal", 2D) = "bump" {}
	_CleanMetallic("Clean Metallic", 2D) = "white"{}

	_DirtyAlbedo("Dirty Albedo",2D) = "white" {}
	_DirtyNormal("Dirty Normal",2D) = "bump" {}
	_DirtyMetallic("Dirty Metallic",2D) = "white"{}

	_Occlusion("Occlusion",2D) = "white"{}

	_Alpha("Alpha (RGB) Alpha(A)", 2D) = "white" {}

	//_LerpValue("Float Value for Transition", Range(0,1)) = 0.0
	}

		SubShader{
		Tags{ "Queue" = "Transparent" "RenderType" = "Transparent" }
		LOD 300

		CGPROGRAM
#pragma surface surf Standard
#include "UnityPBSLighting.cginc"

	sampler2D _CleanAlbedo;
	sampler2D _CleanNormal;
	sampler2D _CleanMetallic;
	sampler2D _DirtyAlbedo;
	sampler2D _DirtyNormal;
	sampler2D _DirtyMetallic;
	sampler2D _Occlusion;

	sampler2D _Alpha;

	//float _LerpValue;

	struct Input {
		float2 uv_CleanAlbedo;
		float2 uv_DirtyAlbedo;
		float2 uv_Alpha;
		float2 uv_DirtyNormal;
		float2 uv_Dirty_Metallic;
	};

	void surf(Input IN, inout SurfaceOutputStandard o) {
		
		fixed4 metallic = tex2D(_CleanMetallic, IN.uv_CleanAlbedo);
		fixed4 dirtyMetallic = tex2D(_DirtyMetallic, IN.uv_DirtyAlbedo);
		fixed3 normal = UnpackNormal(tex2D(_CleanNormal, IN.uv_CleanAlbedo));
		fixed3 dirtyNormal = UnpackNormal(tex2D(_DirtyNormal, IN.uv_DirtyAlbedo));
		fixed4 albedo = tex2D(_CleanAlbedo, IN.uv_CleanAlbedo);
		fixed4 dirtyAlbedo = tex2D(_DirtyAlbedo, IN.uv_DirtyAlbedo);

		fixed4 dirt = tex2D(_DirtyAlbedo, IN.uv_DirtyAlbedo);
		//fixed4 albedo = lerp(tex2D(_CleanAlbedo, IN.uv_CleanAlbedo),tex2D(_DirtyAlbedo, IN.uv_DirtyAlbedo),_LerpValue);
		fixed4 occlusion = tex2D(_Occlusion, IN.uv_CleanAlbedo);
		//fixed4 metallic = lerp(tex2D(_CleanMetallic, IN.uv_CleanAlbedo),tex2D(_DirtyMetallic, IN.uv_DirtyAlbedo),_LerpValue);
		//fixed3 normal = lerp(UnpackNormal(tex2D(_CleanNormal, IN.uv_CleanAlbedo)), UnpackNormal(tex2D(_DirtyNormal, IN.uv_DirtyAlbedo)), _LerpValue);
		fixed4 s = tex2D(_Alpha, IN.uv_CleanAlbedo);


		o.Albedo = dirtyAlbedo.rgb * (s.g * 2) + albedo *(1 - s.g);
		o.Alpha = albedo.a;
		o.Metallic = metallic.r * s.g + dirtyMetallic.r * (1 - s.g);
		o.Smoothness = metallic.a * s.g + dirtyMetallic.a * (1 - s.g);
		o.Occlusion = occlusion;
		o.Normal = dirtyNormal * s.g + normal * (1 - s.g);

	}
	ENDCG
	}
		FallBack "Diffuse"
}

`
The meat of this shader is at the end such as 'o.Albedo = dirtyAlbedo.rgb * (s.g * 2) + albedo *(1 - s.g);' in which the albedo is being modified by the green channel of s. s is the render texture and anywhere the render texture is green the dirty albedo will become transparent and the clean albedo will be opaque.
Note that the code has some commented out code. This was Stephens original code and I decided to leave it in just in case we need it later.

## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._
Aside from the render texture not matching where the sphere is in world space the shader works as expected. You can wipe away the dirty texture to reveal the clean. Moving too fast though.

## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._
* position of the cloth and erased area don't match up correctly.
* moving the cloth too fast causes gaps in the Render texture

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._
possibly Render texture or camera settings need some adjustment.
## BUGS 
