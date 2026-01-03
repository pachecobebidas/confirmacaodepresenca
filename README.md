import { useState } from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { supabase } from '@/integrations/supabase/client';
import { useAccessTracking } from '@/hooks/useAccessTracking';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { RadioGroup, RadioGroupItem } from '@/components/ui/radio-group';
import { Card, CardContent, CardHeader, CardTitle, CardDescription } from '@/components/ui/card';
import { CheckCircle2, User, Users, Sparkles } from 'lucide-react';

const formSchema = z.object({
  employeeName: z.string().trim().min(1, 'Nome é obrigatório').max(100, 'Nome muito longo'),
  hasCompanion: z.enum(['yes', 'no'], { required_error: 'Selecione uma opção' }),
  companionName: z.string().trim().max(100, 'Nome muito longo').optional(),
}).refine((data) => {
  if (data.hasCompanion === 'yes') {
    return data.companionName && data.companionName.length > 0;
  }
  return true;
}, {
  message: 'Nome do acompanhante é obrigatório',
  path: ['companionName'],
});

type FormData = z.infer<typeof formSchema>;

export function ConfirmationForm() {
  const [isSubmitted, setIsSubmitted] = useState(false);
  const [isSubmitting, setIsSubmitting] = useState(false);
  const { markAsConverted } = useAccessTracking();

  const {
    register,
    handleSubmit,
    watch,
    setValue,
    formState: { errors },
  } = useForm<FormData>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      employeeName: '',
      companionName: '',
    },
  });

  const hasCompanion = watch('hasCompanion');

  const onSubmit = async (data: FormData) => {
    setIsSubmitting(true);
    try {
      const accessId = await markAsConverted();

      const { error } = await supabase.from('confirmations').insert({
        access_id: accessId,
        employee_name: data.employeeName.trim(),
        has_companion: data.hasCompanion === 'yes',
        companion_name: data.hasCompanion === 'yes' ? data.companionName?.trim() : null,
      });

      if (error) {
        console.error('Error submitting confirmation:', error);
        return;
      }

      setIsSubmitted(true);
    } catch (err) {
      console.error('Error submitting confirmation:', err);
    } finally {
      setIsSubmitting(false);
    }
  };

  if (isSubmitted) {
    return (
      <Card className="w-full max-w-md mx-auto shadow-xl border-0 bg-card animate-scale-in">
        <CardContent className="pt-12 pb-12 text-center">
          <div className="w-20 h-20 bg-success/10 rounded-full flex items-center justify-center mx-auto mb-6">
            <CheckCircle2 className="w-10 h-10 text-success" />
          </div>
          <h2 className="text-2xl font-display font-semibold text-foreground mb-3">
            Confirmação registrada com sucesso!
          </h2>
          <p className="text-muted-foreground text-lg">
            Obrigado! 🎉
          </p>
        </CardContent>
      </Card>
    );
  }

  return (
    <Card className="w-full max-w-md mx-auto shadow-xl border-0 bg-card animate-fade-in">
      <CardHeader className="text-center pb-2">
        <div className="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
          <Sparkles className="w-8 h-8 text-primary" />
        </div>
        <CardTitle className="text-2xl font-display font-semibold text-foreground">
          Confirmação de Presença
        </CardTitle>
        <CardDescription className="text-muted-foreground text-base mt-2">
          Confraternização {new Date().getFullYear()}
        </CardDescription>
      </CardHeader>
      <CardContent className="pt-6">
        <form onSubmit={handleSubmit(onSubmit)} className="space-y-6">
          <div className="space-y-2">
            <Label htmlFor="employeeName" className="text-sm font-medium text-foreground flex items-center gap-2">
              <User className="w-4 h-4 text-muted-foreground" />
              Nome completo do funcionário
            </Label>
            <Input
              id="employeeName"
              placeholder="Digite seu nome completo"
              {...register('employeeName')}
              className="h-12 bg-muted/50 border-border focus:border-primary transition-colors"
            />
            {errors.employeeName && (
              <p className="text-sm text-destructive">{errors.employeeName.message}</p>
            )}
          </div>

          <div className="space-y-3">
            <Label className="text-sm font-medium text-foreground flex items-center gap-2">
              <Users className="w-4 h-4 text-muted-foreground" />
              Você irá levar acompanhante?
            </Label>
            <RadioGroup
              onValueChange={(value) => setValue('hasCompanion', value as 'yes' | 'no')}
              className="flex gap-4"
            >
              <div className="flex items-center space-x-2">
                <RadioGroupItem value="yes" id="yes" />
                <Label htmlFor="yes" className="cursor-pointer font-normal">Sim</Label>
              </div>
              <div className="flex items-center space-x-2">
                <RadioGroupItem value="no" id="no" />
                <Label htmlFor="no" className="cursor-pointer font-normal">Não</Label>
              </div>
            </RadioGroup>
            {errors.hasCompanion && (
              <p className="text-sm text-destructive">{errors.hasCompanion.message}</p>
            )}
          </div>

          {hasCompanion === 'yes' && (
            <div className="space-y-2 animate-fade-in">
              <Label htmlFor="companionName" className="text-sm font-medium text-foreground">
                Nome do acompanhante
              </Label>
              <Input
                id="companionName"
                placeholder="Digite o nome do acompanhante"
                {...register('companionName')}
                className="h-12 bg-muted/50 border-border focus:border-primary transition-colors"
              />
              {errors.companionName && (
                <p className="text-sm text-destructive">{errors.companionName.message}</p>
              )}
            </div>
          )}

          <Button
            type="submit"
            disabled={isSubmitting}
            className="w-full h-12 text-base font-medium bg-primary hover:bg-primary/90 transition-all"
          >
            {isSubmitting ? 'Enviando...' : 'Confirmar Presença'}
          </Button>
        </form>
      </CardContent>
    </Card>
  );
}
